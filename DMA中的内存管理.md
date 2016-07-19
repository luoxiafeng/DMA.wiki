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

 int sg_alloc_table(struct sg_table *table, unsigned int nents, gfp_t gfp_mask)      
  {                                                                                   
      int ret;                                                                        
      //nents,就表示page的数目；也就是scatterlist table中scatterlist的个数；n entry                                                                          
      ret = __sg_alloc_table(table, nents, SG_MAX_SINGLE_ALLOC,                       
                     gfp_mask, sg_kmalloc);                                           
      if (unlikely(ret))                                                              
          __sg_free_table(table, SG_MAX_SINGLE_ALLOC, sg_kfree);                      
                                                                                      
      return ret;                                                                     
  }                                                                                   
  EXPORT_SYMBOL(sg_alloc_table);





















