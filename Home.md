Welcome to the 2017_graduationProject wiki!
This is document about project update.

## Improving _Indoor Positioning System_
> Reason why
1. I don't know about other beacons, but it seemed that the RSSI value of the beacon we used swings a lot and broken often.
2. We have to place beacon in a lot of places with a fixed standard but is there a better way? If not, is there any way to initialization of beacon value?
3. Is there any way to improve O(n) when calculating position using beacons?

## Improving _User Convenience_
> Reason why
1. There is two application for two users - patients and carers, but I think it's confusing user. I want to merge them together.
2. I think it's possible to remove raspberry pi in this project. To do this, first we have to move calculating position and deciding danger situation function to patient's application. Second, we need to get the sensors to send values wireless.
3. I'm considering chatbot in carer's application to help them understand the system. This function is optional.
4. Database Interrupt when sensor data rises.

## _Scalability_
> Reason why
1. In this project, we need fixed number of beacons. Of course, we need at least 3 beacons to track position(I think), but what if we have less beacons, or area is so large that we need more beacons?
