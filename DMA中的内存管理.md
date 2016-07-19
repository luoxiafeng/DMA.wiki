1.为DMA的请求数据长度计算page的数量
很显然，不满一个page的要按照一个page计算。这就需要我们记住驱动编程的一个技巧。按page对齐。
int  pages = (length + page_size -1 )/page_size;
int  pages = DIV_ROUND_UP(length,page_size); //这个是内核中的一个宏定义。你可以自己算。但是不标准。

2.分配内存
struct  sg_table  sgt_rx;
sg_alloc_table(&sgt_rx, pages, GFP_ATOMIC);
这个函数虽然看不懂，但是很显然就是分配pages个页。

3.这次我要下狠心研究一下sg_alloc_table这个函数的代码。因为google搜索不到。
我们看spi-imapxq3f.c中的调用：
sg_alloc_table(&pl022->sgt_rx, pages, GFP_ATOMIC);  //第一个参数是sg_table结构体指针。第二个参数是page的数目；

` int sg_alloc_table(struct sg_table *table, unsigned int nents, gfp_t gfp_mask)      `
  `{                                                                                   `
      `int ret;                                                                        `
      `//nents,就表示page的数目；也就是scatterlist table中scatterlist的个数；n entry                                                                          `
      `ret = __sg_alloc_table(table, nents, SG_MAX_SINGLE_ALLOC,                       `
                     `gfp_mask, sg_kmalloc);                                           `
      `if (unlikely(ret))                                                              `
          `__sg_free_table(table, **SG_MAX_SINGLE_ALLOC**, sg_kfree);                      `
                                                                                      
      `return ret;                                                                     `
  `}                                                                                   `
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
          if (alloc_size > max_ents) {                                            
              alloc_size = max_ents;                                              
              sg_size = alloc_size - 1;                                           
          } else                                                                  
              sg_size = alloc_size;                                               
                                                                                  
          left -= sg_size;                                                        
                                                                                  
          sg = alloc_fn(alloc_size, gfp_mask);                                    
          if (unlikely(!sg)) {   
             if (prv)                                                            
                  table->nents = ++table->orig_nents;                             
                                                                                  
              return -ENOMEM;                                                     
          }                                                                       
                                                                                  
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


















