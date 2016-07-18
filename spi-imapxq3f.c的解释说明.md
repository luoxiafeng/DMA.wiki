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














