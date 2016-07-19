1. 为DMA的请求数据长度计算page的数量
很显然，不满一个page的要按照一个page计算。这就需要我们记住驱动编程的一个技巧。按page对齐。
int  pages = (length + page_size -1 )/page_size;
int  pages = DIV_ROUND_UP(length,page_size); //这个是内核中的一个宏定义。你可以自己算。但是不标准。

2. 分配内存
struct  sg_table  sgt_rx;
sg_alloc_table(&sgt_rx, pages, GFP_ATOMIC);
这个函数虽然看不懂，但是很显然就是分配pages个页。

3. 这次我要下狠心研究一下sg_alloc_table这个函数的代码。因为google搜索不到。
我们看spi-imapxq3f.c中的调用：
sg_alloc_table(&pl022->sgt_rx, pages, GFP_ATOMIC);  //第一个参数是sg_table结构体指针。第二个参数是page的数目；

`int sg_alloc_table(struct sg_table *table, unsigned int nents, gfp_t gfp_mask)      `
  `{                                                                                   `
      `int ret;                                                                    `
      `//nents,就表示page的数目；也就是scatterlist table中scatterlist的个数；n entry`
      `ret = __sg_alloc_table(table, nents, SG_MAX_SINGLE_ALLOC,                       `
                     `````gfp_mask, sg_kmalloc);                                           `
      `if (unlikely(ret))                                                              `
          `__sg_free_table(table, **SG_MAX_SINGLE_ALLOC**, sg_kfree);                      `
                                                                                      
      `return ret;                                                                    `
 `}                                                                             `
  `EXPORT_SYMBOL(sg_alloc_table);`

4. __sg_alloc_table函数源码

int __sg_alloc_table(struct sg_table *table, unsigned int nents,                
               unsigned int max_ents, gfp_t gfp_mask,                             
               sg_alloc_fn *alloc_fn)                                             
  {                                                                               
      struct scatterlist *sg, *prv;                                               
      unsigned int left;                                                          
                                                                               
  #ifndef ARCH_HAS_SG_CHAIN                                                       
      if (WARN_ON_ONCE(nents > max_ents))                                         
          return -EINVAL;                                                         
  #endif                                                                          
      //链表结构体清空                                                                          
      memset(table, 0, sizeof(*table));                                           
      //这里说白了就是调用kmalloc进行动态内存分配。left表示剩下多少个page还没有分配内存。                                                                           
      left = nents;                                                               
      prv = NULL;                                                                 
      do {                                                                        
          unsigned int sg_size, alloc_size = left;                                
          //很显然，为了系统性能的考虑，每次调用kmalloc分配内存的大小是有上限的。
          //（1）假设每次分配内存的上限是100个page；现在需要120个。则第一次分配100个  
          //（2）第二次循环的时候，再分配剩下的20个。
          //（3）就这么简单。                                                        
          if (alloc_size > max_ents) {                                            
              alloc_size = max_ents;                                              
              sg_size = alloc_size - 1;                                           
          } else                                                                  
              sg_size = alloc_size;                                               
                                                                                  
          left -= sg_size;                                                        
          //sg是结构体指针，指向结构体数组。                                                                       
          sg = alloc_fn(alloc_size, gfp_mask);                                    
          if (unlikely(!sg)) {   
             if (prv)                                                            
                  table->nents = ++table->orig_nents;                             
                                                                                  
              return -ENOMEM;                                                     
          }                                                                       
          //对结构体数组的成员进行初始化。                                                                        
          sg_init_table(sg, alloc_size);                                          
          table->nents = table->orig_nents += sg_size;                            
                                                                                  
          /*                                                                      
           * If this is the first mapping, assign the sg table header.            
           * If this is not the first mapping, chain previous part.               
           */                                                                     
          if (prv)                                                                
              sg_chain(prv, max_ents, sg);                                        
          else                                                                    
              table->sgl = sg;                                                    
          //将动态分配的内存指针，保存在table结构体中。                                                                      
          /*                                                                      
           * If no more entries after this one, mark the end                      
           */                                                                     
          if (!left)                                                              
              sg_mark_end(&sg[sg_size - 1]);                                      
                                                                                  
          prv = sg;                                                               
      } while (left);                                                             
                                                                                  
      return 0;                                                                   
  }                                                                               
  EXPORT_SYMBOL(__sg_alloc_table);                  

5.函数指针alloc_fc的定义
static struct scatterlist *sg_kmalloc(unsigned int nents, gfp_t gfp_mask)           
  {        
      //如果请求的page数目刚好是最大值（4k个），则直接分配一个物理页面    
      //否则调用kmalloc分配小片内存。                                                                
      if (nents == SG_MAX_SINGLE_ALLOC) {                                             
          /*                                                                          
           * Kmemleak doesn't track page allocations as they are not                  
           * commonly used (in a raw form) for kernel data structures.                
           * As we chain together a list of pages and then a normal                   
           * kmalloc (tracked by kmemleak), in order to for that last                 
           * allocation not to become decoupled (and thus a                           
           * false-positive) we need to inform kmemleak of all the                    
           * intermediate allocations.                                                
           */                                                                         
          void *ptr = (void *) __get_free_page(gfp_mask);                             
          kmemleak_alloc(ptr, PAGE_SIZE, 1, gfp_mask);                                
          return ptr;                                                                 
      } else                                                                          
          return kmalloc(nents * sizeof(struct scatterlist), gfp_mask);               
  } 
注意，这里分配的是scatterlist结构体大小的内存！！！而是是n个。也就是说：：：：：：：
> ## **有多少个page（nents），就对应多少个scatterlist结构体。**

6.sg_init_table函数的定义
  void sg_init_table(struct scatterlist *sgl, unsigned int nents)                     
  {                                                                                   
      memset(sgl, 0, sizeof(*sgl) * nents);                                           
  #ifdef CONFIG_DEBUG_SG                                                              
      {                                                                               
          unsigned int i;                                                             
          for (i = 0; i < nents; i++)                                                 
              sgl[i].sg_magic = SG_MAGIC;                                             
      }                                                                               
  #endif                                                                              
      sg_mark_end(&sgl[nents - 1]);                                                   
  }                                                                                   
  EXPORT_SYMBOL(sg_init_table);
 这个函数没啥特殊的。就是对数组中所有的scatterlist结构体成员sg_magic进行赋值。

7. 看好了，我们现在是要申请pages*4k大小的内存，从上面的代码我们可以看出，我们现在只是分配了pages个scatterlist结构体的内存。我们目前只只分配了一个结构体数组。

8.对dma的scatterlist数组进行设置 
我们不妨先来看看是怎么调用的：  
setup_dma_scatter(pl022, pl022->rx,pl022->cur_transfer->len, &pl022->sgt_rx);其中
参数1：不解释
参数2：rx的数据buffer，需要将读出来的数据填充到这个buffer中。
参数3：rx的长度
参数4：sg_table结构体，里面有scatterlist一维数组的首地址

函数定义：
static void setup_dma_scatter(struct pl022 *pl022,                              
                    void *buffer,                                                 
                    unsigned int length,                                          
                    struct sg_table *sgtab)                                       
  {                                                                               
      struct scatterlist *sg; //这是一个一维数组                                                   
      int bytesleft = length; //这就是一个消耗模式。bytesleft表示剩余。                                                   
      void *bufp = buffer;    //第二个参数表示，要将从flash拿到的数据填充到这个buffer中。                                                     
      int mapbytes;                                                               
      int i;                                                                      
      //表示rx不为空。                                                                       
      if (buffer) {       
          //这就是一个遍历，我们已经说过scatterlist就是一个数组！遍历数组没啥大不了的。
          //同时，我们也说了，一个scatterlist对应一个page。scatterlist组成一个数组。
          //DMA传输的数据总长度占用几个page，就有多少个scatterlist结构体。  
          //有可能最后一个scatterlist（总数据长度我们按照page对齐，但是最后一个有很大可能不满足一个page）                                                     
          for_each_sg(sgtab->sgl, sg, sgtab->nents, i) {                        
              /*                                                                  
               * If there are less bytes left than what fits                      
               * in the current page (plus page alignment offset)                 
               * we just feed in this, else we stuff in as much                   
               * as we can.                                                       
               */                                                                 
              if (bytesleft < (PAGE_SIZE - offset_in_page(bufp)))                 
                  mapbytes = bytesleft;                                           
              else                                                                
                  mapbytes = PAGE_SIZE - offset_in_page(bufp);   
              //可以推断，mapbytes大多数情况下应该等于一个page大小（4k）                 
              sg_set_page(sg, virt_to_page(bufp),                                 
                      mapbytes, offset_in_page(bufp));                            
              bufp += mapbytes;                                                   
              bytesleft -= mapbytes;                                              
              dev_dbg(&pl022->adev->dev,                                          
                  "set RX/TX target page @ %p, %d bytes, %d left\n",              
                  bufp, mapbytes, bytesleft);                                     
          }                                                                       
      } else {  
        /* Map the dummy buffer on every page */                                
          for_each_sg(sgtab->sgl, sg, sgtab->nents, i) {                          
              if (bytesleft < PAGE_SIZE)                                          
                  mapbytes = bytesleft;                                           
              else                                                                
                  mapbytes = PAGE_SIZE;   
              //第一个参数是scatterlist
              //第二个参数是dma的buffer（在dma通道申请之前，会准备rx和tx的buffer），将虚拟地址转化为物理page号
              //第三个参数是：映射长度                                        
              sg_set_page(sg, virt_to_page(pl022->dummypage),                     
                      mapbytes, 0);                                               
              bytesleft -= mapbytes;                                              
              dev_dbg(&pl022->adev->dev,                                          
                  "set RX/TX to dummy page %d bytes, %d left\n",                  
                  mapbytes, bytesleft);                                           
                                                                                  
          }                                                                       
      }                                                                           
      BUG_ON(bytesleft);                                                          
  }                          

9. 给scatterlist设置对应的page物理页面
  static inline void sg_set_page(struct scatterlist *sg, struct page *page,       
                     unsigned int len, unsigned int offset)                       
  {                                                                               
      sg_assign_page(sg, page);                                                   
      sg->offset = offset;                                                        
      sg->length = len;                                                           
  }










