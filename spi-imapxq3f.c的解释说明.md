1. 结构体的定义
  struct dma_slave_config {                                                           
      enum dma_transfer_direction direction;    //表示DMA传输的方向。                                 
      dma_addr_t src_addr;                      //数据源地址                                                  
      dma_addr_t dst_addr;                      //数据目标地址                                       
      enum dma_slave_buswidth src_addr_width;   //数据源的地址宽度                                      
      enum dma_slave_buswidth dst_addr_width;   //目的数据的地址宽度                                 
      u32 src_maxburst;                         //数据源bust请求的最大字节数                                      
      u32 dst_maxburst;                         //目标数据的burst请求最大字节数                                      
      bool device_fc;                                                                 
      unsigned int slave_id;                    //从设备的id                                        
  };  

2.外围设备通道
 struct dma_chan {                                                               
      struct dma_device *device;                                                  
      dma_cookie_t cookie;                                                        
      dma_cookie_t completed_cookie;                                                                                                                            
      /* sysfs */                                                                 
      int chan_id;   //DMA的外围设备ID号                                                             
      struct dma_chan_dev *dev;                                                   
                                                                                  
      struct list_head device_node;                                               
      struct dma_chan_percpu __percpu *local;                                     
      int client_count;                                                           
      int table_count;                                                            
      void *private;                                                              
  }; 

3.设备描述符
typedef void (*dma_async_tx_callback)(void *dma_async_param);                       
  /**                                                                                 
   * struct dma_async_tx_descriptor - async transaction descriptor                    
   * ---dma generic offload fields---                                                 
   * @cookie: tracking cookie for this transaction, set to -EBUSY if                  
   *  this tx is sitting on a dependency list                                         
   * @flags: flags to augment operation preparation, control completion, and          
   *  communicate status                                                              
   * @phys: physical address of the descriptor                                        
   * @chan: target channel for this operation                                         
   * @tx_submit: set the prepared descriptor(s) to be executed by the engine          
   * @callback: routine to call after this operation is complete                      
   * @callback_param: general parameter to pass to the callback routine               
   * ---async_tx api specific fields---                                               
   * @next: at completion submit this descriptor                                      
   * @parent: pointer to the next level up in the dependency chain                    
   * @lock: protect the parent and next pointers                                      
   */                                                                                 
  struct dma_async_tx_descriptor {                                                    
      dma_cookie_t cookie;                                                            
      enum dma_ctrl_flags flags; /* not a 'long' to pack with cookie */               
      dma_addr_t phys;       //dma的物理地址                                                         
      struct dma_chan *chan;       //dma外围设备通道                                                   
      dma_cookie_t (*tx_submit)(struct dma_async_tx_descriptor *tx);                  
      dma_async_tx_callback callback;      //回调函数                                           
      void *callback_param;   //回调函数参数                                                        
  #ifdef CONFIG_ASYNC_TX_ENABLE_CHANNEL_SWITCH                                        
      struct dma_async_tx_descriptor *next;                                           
      struct dma_async_tx_descriptor *parent;                                         
      spinlock_t lock;                                                                
  #endif                                                                              
  }; 

4.设置dma的burst length，当spi发起一次burst请求的时候，dma burst的次数，每次burst的数据量为dma的宽度。

5.计算当前dma搬运数据的长度占据多少个page，为了申请buffer。这里的buffer是按照page（4k）对齐的。














