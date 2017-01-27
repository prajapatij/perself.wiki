##  Aspects of tuning
 There are multiple aspects of the distributed systems (for storage and processing) which could be optimized or tuned individually or as a series of configuration changes which will help gain the desired performance and stability for datasets.
Here are the major aspects to be looked upon while working with distributed systems.
### Storage 
Storage optimization includes   
a)	Utilization of disk space while data at rest  
b)	Utilization of temp space while data is stored for intermediate processing stages  
c)	Large number of small size files vs Large files with random access  
d)	Compression of data   
e)	Skewed data storage. This means individual node(s) on the cluster has more data than the other at all the time.  

### Processing
Process optimization or processing load includes  
a)	Utilization of memory   
b)	Utilization of CPU cores  
c)	Skewed processes. This means individual worker (processing) node receives more query load.  
d)	Parallelization    

### Network usage
Network utilization optimization for a distributed processing includes  
a)	Co-locating data by storage  
b)	Co-locating process by data  
c)	Reducing number of network I/O  
d)	Compression during network transfer  
