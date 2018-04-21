This is an internal meeting note while deciding the total wait time calculation, but it also gives insight on why the whole concept of queue number insertion works. 

**Section 2 - 4** is especially relevant to it.

## IMPORTANT MESSAGE

There are a couple of things that need to be cleared about total ETA

## TL;DR What does it mean to our project?

Implementation wise, we need to change our current formula to calculate ETA, and we need to realise that the significance of this app is that it saves people’s time spent on waiting in queue by offsetting the travel time.

`ETA = max {estimated travel time, estimated queue waiting time}`

## 1. We are NOT estimating the time it takes from departure to the time you eventually see the doctor,  provided that the user first arrives at the clinic and then get a queue number **(appended to the tail of the queue, which is NOT what our application does)**

If that were the case, by making a simple addition of travel_time + queue_length * avg_waiting_time, we are not considering the fact that the queue will change during our travel.

The formula above assumes that the queue length will 
* Not a single patient was notified, and no new patients are coming in
or
* New patients admitted into clinic strictly equals to the patients leaving the clinic

However, in the real world scenario, neither of the above cases will likely to be true. It is more likely that:
* Scenario 1: New patients admitted into clinic is greater than the patients leaving the clinic
or
* Scenario 2: New patients admitted into clinic is less than the patients leaving the clinic

In scenario 1, our ETA will be an underestimation, whereas in scenario 2, our ETA will be an overestimation.

In reality, some clinic will be more biased towards 1, others towards 2, and it is also highly relevant to the time of the day.

Therefore using the formula above for this estimation is undoubtedly biased

If you want an unbiased result of the ETA in this sense, you could probably make it a research project.

## 2. Instead, we are assuming that by making a booking on your phone app is equivalent to physically being at the clinic and request for a queue number (i.e. appended to the queue **at the time of booking**)

If we still use the formula as mentioned in section 1 in this case, we are assuming that not a single patient in clinic is notified during travel time. (this is the ONLY possible case in our insertion algorithm, note that we don’t care if any new patients coming)

This is clearly an overestimate of ETA, because it’s highly unlikely that the queue is not moving forward during user’s travel time.

The purpose of our app is to save people's time when visiting the clinic. When the user makes a booking through our app, as long as the user arrives within the ETA, the time the user spent on waiting in queue is one way or the other offset by his/her traveling time.

* If travel time >= actual queue waiting time, the user can immediately see the doctor by the time he / she arrives
* If travel time < actual queue waiting time, the user need to wait for {travel time - actual queue waiting time}

Therefore by using our [insertion algorithm](https://drive.google.com/file/d/1r_45qO3Hvkm0BnTFtrSOqlcUKvN3yWzQ/view?usp=sharing), the actual time it takes to see the doctor is max {travel time, actual queue waiting time}, which means that our 

`ETA = max {estimated travel time, estimated queue waiting time}`

If the user takes reasonably more time than the ETA to arrive at the clinic, he / she will be penalised by moving his queue number backward randomly (but not to the tail of the queue), if the user takes considerably more time than the ETA, his /her queue number will be appended at the tail of the queue.

However, if the user take exactly the same ETA to arrive at the hospital, he will enjoy the benefit of immediately seeing the doctor on check in. But if the user take slightly less than ETA to arrive, the the user need to wait for a while in the queue.

Therefore, it’s crucial that ETA is an overestimate, but shouldn’t overestimate much.

## 3. What if everyone started using our app?

The ETA won’t change because everytime the user makes a booking, it will peek into the CURRENT queue, and the user can still save his / her time.

## 4. How about Reactivate and Late Check-in?
Our insertion algorithm works as long as the generated queue number is monotonically increasing for user who are on time and not does not reactivate his queue. This means that reactivate and late check in does not affect the insertion, in fact the algorithm will skip any reactivate or late check ins during insertion.

