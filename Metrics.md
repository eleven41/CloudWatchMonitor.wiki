# Metrics

This application will submit the following metrics to CloudWatch:

### Disk Metrics

* DiskSpaceUtilization - Drive space used, as a percent of total drive size
* DiskSpaceUsed - Amount of drive space used, in bytes
* DiskSpaceAvailable - Amount of drive space available, in bytes

The dimensions of the disk metrics will be by instance ID and by drive (C, D, E, etc.)

### Memory Metrics

* MemoryUtilization - Total memory used (physical + virtual), as a percent of total memory
* MemoryUsed - Amount of memory used, in bytes
* MemoryAvailable - Amount of memory available, in bytes
* PhysicalMemoryUtilization - Total physical memory used, as a percent of total physical memory
* PhysicalMemoryUsed - Amount of physical memory used, in bytes
* PhysicalMemoryAvailable - Amount of physical memory available, in bytes
* VirtualMemoryUtilization - Total virtual memory used, as a percent of total virtual memory
* VirtualMemoryUsed - Amount of virtual memory used, in bytes
* VirtualMemoryAvailable - Amount of virtual memory available, in bytes

The dimensions of the memory metrics will be by instance ID.

All of the above metrics are in the System/Windows namespace.