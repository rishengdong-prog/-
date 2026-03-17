graph TD
    Start([开始]) --> DataCollection["采集全局训练数据<br/>(包含NLOS误差的TDOA)"]
    
    subgraph Offline["【离线阶段】模型训练"]
        DataCollection --> DataPartition["将训练数据按空间分区进行分割<br/>(划分为N个地理分区)"]
        
        DataPartition --> GlobalData["全局训练数据集<br/>(所有分区合并)"]
        DataPartition --> PartitionData["分区1~N训练数据集<br/>(各分区数据)"]
        
        GlobalData --> GlobalTrain["训练全局神经网络<br/>Input: TDOA [τ1, τ2, τ3]<br/>Output: 分区标签"]
        PartitionData --> PartitionTrain["训练分区神经网络<br/>Input: TDOA [τ1, τ2, τ3]<br/>Output: 坐标 x, y, z"]
        
        GlobalTrain --> GlobalModel["全局神经网络完成<br/>(权重: W_global)"]
        PartitionTrain --> PartitionModel["分区1~N神经网络完成<br/>(权重: W_1...W_N)"]
        
        GlobalModel --> SaveModel["保存所有模型权重"]
        PartitionModel --> SaveModel
    end
    
    SaveModel --> OnlineStart["【在线阶段】实时定位"]
    
    subgraph Online["【在线阶段】实时定位"]
        OnlineStart --> MeasureTDOA["测量得到TDOA值<br/>(包含NLOS误差)<br/>TDOA = [τ1, τ2, τ3]"]
        
        MeasureTDOA --> GlobalInference["步骤1: 输入全局神经网络<br/>使用权重 W_global"]
        
        GlobalInference --> GlobalOutput["全局神经网络推理<br/>Output: 分区概率分布<br/>partition_prob = [p1, p2, ..., pN]"]
        
        GlobalOutput --> SelectPartition["确定最可能的分区<br/>partition_id = argmax(partition_prob)"]
        
        SelectPartition --> LoadPartitionModel["步骤2: 加载对应分区模型<br/>加载权重 W_partition"]
        
        LoadPartitionModel --> PartitionInference["输入分区神经网络<br/>使用权重 W_partition"]
        
        PartitionInference --> PartitionOutput["分区神经网络推理<br/>Output: 坐标估计<br/>[x, y, z]"]
        
        PartitionOutput --> FinalResult["【最终输出】<br/>放电源定位坐标:<br/>x, y, z<br/>(高精度定位结果)"]
    end
    
    FinalResult --> End([结束])
    
    style Offline fill:#e1f5ff,stroke:#01579b,stroke-width:2px
    style Online fill:#f3e5f5,stroke:#4a148c,stroke-width:2px
    style SaveModel fill:#fff3e0,stroke:#e65100,stroke-width:2px
    style FinalResult fill:#e8f5e9,stroke:#1b5e20,stroke-width:2px
    style Start fill:#fce4ec,stroke:#880e4f,stroke-width:2px
    style End fill:#fce4ec,stroke:#880e4f,stroke-width:2px

    
