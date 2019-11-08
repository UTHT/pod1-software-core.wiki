# Communications Protocol - LCM

LCM (Lightweight Communications and Marshalling) is a communication protocol developed by MIT on top of UDP Multicast. It’s targeted at real-time systems, where low latency and high bandwidth is critical, and so proves incredibly useful to a system like the Hyperloop. All data is transferred through “channels”. It is based on the Publish/Subscribe communications model, where recipients can “subscribe” to a channel they wish to receive data from. The data gets sent to every member in the network, but only the subscribers of the channel accept the data. Figure 1 demonstrates this concept.
![pub_sub](comms-media/pub_sub_visual.png)
### Figure 1 : Visual representation of the publish / subscribe method

A list and description of our channels are yet to be decided.

# System Health - Health Monitor



# Physical Communication

