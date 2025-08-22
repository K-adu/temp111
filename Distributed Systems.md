

Coordination
	means managing interaction between dependencies among activities
	mechanisms and protocols
	multiple independent nodes work together
why coordination
	concurrency
	partial failure
	network uncertaninity
	no shared clock
	no sharead memory
	deadlocks or race conditions
coordination
	consistency
	clock sync
	ordering of events
	fault tolerance
	multual exclusion
scenerios
	banking coordination systems
	distributed db on bank to avoid conflict
google spanner
	distribute db
	use of paxos for distributed consensus
	truetime api for clock sync

clocks/timer
	notion of time giver
	2 types
		physical
			records passage of time
			used to adjust time of nodes
			follows wall clock time
			problem
				system running on different clcok might give different result on read
		logical
			mechanism of capturing chronological and casual relationships
			assign logical timestamp to prevent "happen-before" relationships
			example 
				multiplayer online game
				chat apps
how do we order evnt running on physically seperated systemd? each system have different clock?
	clock synchronization
		all system having same time
		in centralized system
			it works causes it asks the os for the time
		in distributed system 
			skew rate is high
			clock gradually might go out of sync
		
![[Pasted image 20250822131637.png]]

two ways to sync physical clock
	external clock sync
		network time protocol
			like getting UTC 
	internal clock sync
		the berkeley algorithm
External clock sync
![[Pasted image 20250822131928.png]]

![[Pasted image 20250822132009.png]]

Internal clock sync
	each node share physical clock with other node and set the new clock vlaue accordinglu for clock sync
	Berkeley algorithm
		time server/master node is active polling every machine
		jalse chai time broadacast garcha to all the node as a response time=???
		then all nodes

		step 1 :
			time time daemon tells the other machine its time and asks for their
		step 2:
			all node response with how far ahead or behaind they are wrt to the master node
			step 3:
				based on the node master computes the average time and tell each machine to adjust its clock


•Consider 4 systems running different physical clock with current time 10:25, 10:29, 11:30, 11:45, 11:00. •Use Berkeley algorithm for Clock synchronization and determine the synchronized time.
![[Pasted image 20250822140805.png]]
 logical clock
	mechanism for capturing chronological and causal relationships in a distributed system.
	Distributed systems may have no physically synchronous global clock, so a logical clock allows global ordering on events from different processes in such systems.
	It is virtual timespan which is unrelated to real time.

Lamport's logical clock
	a--->b each message has to carry the timestamp of the senders clock
	To synchronize logical clocks, Lamport defined a relation called “happens before”.
	The expression a → b is read “event a happens before event b” and means that all processes agree that first event a occurs, then afterward, event b occurs.
	If a and b are events in the same process, and a occurs before b, then a → b is true
	If a is the event of a message being sent by one process, and b is the event of the message being received by another process, then a → b is also true.
	Happens-before is a transitive relation, so if a → b and b → c, then a → c
	if receivers clock < message timestamp
		set system clock to (message timestamp + 1)
problem with lamport clock
	it doesnot capture causality
	we need vector clock to captrure causality
A **Lamport timestamp** is **not real time** ⏰.  
It is simply an **integer counter** maintained by each process.

- Suppose we have processes P1,P2,…Pn
    
- Each process keeps a **local clock value** `LCi`.
    
- Every **event** (computation, send, receive) increments or updates this value.
    

So the **measurement** is the integer value of that clock at the time of the event.

Example with 2 processes:

- Initial clocks: LC1=0,LC2=0
- P1 executes event `a`: LC1=1.
- P1 sends a message with timestamp 1.
    
- P2 receives it (LC2 = max(LC2,1)+1 = 2).
    
So the timestamps (measurement values) become:
- `a` = 1
- message received = 2

The measurement shows **relative ordering**, not physical time.

---

## 🔹 Implementation (Diagram)

![[Pasted image 20250822141510.png]]

lamport timestamp
assign time stamp C(e)
initially value is 0
each time a process performs an event it increment the value
if a nd b are 2 events and a->b then C(a) < C(b)
for all distinct a and b C(a) != C(b)
each process Pi maintains a logical counter Ci
steps
for each event Pi, Ci incremented by 1
each time a message is send by Pi then it receives a timestamp ts(m) = Ci
whenever a message is received by a process Cj then time is set to max{Cj, ts(m)}
then executes the step before passing m to the application
```
Three computers, A, B, and C communicate using a protocol that implements Lamport logical clocks. At the beginning of time, all three computers begin with their logical clock set to zero. Later, the following sequence of events occurs: • A sends message M1 to B • C sends message M2 to B • B receives M2 before M1 • B replies message M3 to C first, and then message M4 to A • After receiving message M3, C sends message M5 to A 1. Indicate the time included with the messages as they are sent at each step. Send(M1, _ ), Send(M2, _ ), Send(M3, _ ), Send(M4, _ ), Send(M5, _ ) 2. After all of these messages have been sent and received, determine the logical clock of each computer.

# Lamport Logical Clocks — Worked Example (A, B, C)

All clocks start at **0**.  
Rules:

- **Local/Send:** `LC := LC + 1` (timestamp attached to the message)
    
- **Receive(msg.ts):** `LC := max(LC, msg.ts) + 1`
    

Given sequence:

1. A sends **M1**→B
    
2. C sends **M2**→B
    
3. B receives **M2** before **M1**
    
4. B replies **M3**→C first, then **M4**→A
    
5. After **C receives M3**, C sends **M5**→A
    

---

## 1) Message timestamps at send

|Message|Sender → Receiver|Sender clock evolution|**Timestamp attached**|
|---|---|---|---|
|M1|A → B|A: 0 → **1** (send)|**1**|
|M2|C → B|C: 0 → **1** (send)|**1**|
|M3|B → C|B after recv M2: 0 → recv(1) ⇒ **2**; then send ⇒ **3**|**3**|
|M4|B → A|Next send from B: **3 → 4**|**4**|
|M5|C → A|C recv M3: max(1,3)+1 ⇒ **4**; then send ⇒ **5**|**5**|

**Answer (send times):**  
`Send(M1, 1), Send(M2, 1), Send(M3, 3), Send(M4, 4), Send(M5, 5)`

---

## 2) Final logical clocks after all sends & receives

We now apply receives:

- **B receives M2 (before M1):** `LB = max(0,1)+1 = 2`
    
- **B sends M3:** `LB = 3`
    
- **B sends M4:** `LB = 4`
    
- **B later receives M1:** `LB = max(4,1)+1 = **5**` → **B ends at 5**
    
- **C receives M3 (ts=3):** `LC = max(1,3)+1 = 4`
    
- **C sends M5:** `LC = **5**` → **C ends at 5**
    
- **A receives M4 (ts=4) and M5 (ts=5):**  
    M4 and M5 are **concurrent** (no causal order between them), so arrival order is not fixed. Two valid outcomes:
    
    - If **A receives M4 then M5**:
        
        - After M4: `LA = max(1,4)+1 = 5`
            
        - After M5: `LA = max(5,5)+1 = **6**` → **A ends at 6**
            
    - If **A receives M5 then M4**:
        
        - After M5: `LA = max(1,5)+1 = 6`
            
        - After M4: `LA = max(6,4)+1 = **7**` → **A ends at 7**
            

> Because M4 and M5 are concurrent, **both final values for A (6 or 7)** are consistent with Lamport’s rules, depending on which arrives first.
```
```
# Vector Clocks — Example (A, B, C)

- Initial state:
    
    - **A = (0,0,0)**
        
    - **B = (0,0,0)**
        
    - **C = (0,0,0)**
        

Rules:

- **Local/Send event at Pi:** increment `Vi[i]`.
    
- **Receive message with vector Vmsg:** `Vi = max(Vi, Vmsg)` elementwise, then increment `Vi[i]`.
    

---

## 1) Vector timestamps of sent messages

|Step|Action|Vector Clock Updates|Message Timestamp|
|---|---|---|---|
|1|**A sends M1 → B**|A: (0,0,0) → (1,0,0)|M1 = **(1,0,0)**|
|2|**C sends M2 → B**|C: (0,0,0) → (0,0,1)|M2 = **(0,0,1)**|
|3|**B receives M2 first**|B: max((0,0,0),(0,0,1))=(0,0,1); then increment B: (0,1,1)|—|
|4|**B sends M3 → C**|B: (0,1,1) → (0,2,1)|M3 = **(0,2,1)**|
|5|**B sends M4 → A**|B: (0,2,1) → (0,3,1)|M4 = **(0,3,1)**|
|6|**B receives M1**|B: max((0,3,1),(1,0,0)) = (1,3,1); then increment B: (1,4,1)|—|
|7|**C receives M3**|C: max((0,0,1),(0,2,1)) = (0,2,1); then increment C: (0,2,2)|—|
|8|**C sends M5 → A**|C: (0,2,2) → (0,2,3)|M5 = **(0,2,3)**|
|9|**A receives M4**|A: max((1,0,0),(0,3,1))=(1,3,1); then increment A: (2,3,1)|—|
|10|**A receives M5**|A: max((2,3,1),(0,2,3))=(2,3,3); then increment A: (3,3,3)|—|

---

## 2) Final Vector Clocks

- **A = (3,3,3)**
    
- **B = (1,4,1)**
    
- **C = (0,2,3)**
    

---

## 3) Message Vector Timestamps

- `Send(M1, (1,0,0))`
    
- `Send(M2, (0,0,1))`
    
- `Send(M3, (0,2,1))`
    
- `Send(M4, (0,3,1))`
    
- `Send(M5, (0,2,3))`
    

---

✅ With vector clocks, concurrency can be detected: e.g., `M1 (1,0,0)` and `M2 (0,0,1)` are **concurrent** since neither ≤ the other.
```
Vector clock
A vector clock is a technique used in distributed systems to record and compare the temporal ordering of events.
It is a data structure that consists of a vector of integers, where each element of the vector represents the logical clock of a particular process in the distributed system

Each process tracks its own logical time as well as the logical time of all other processes in system. •Vector clock VC(a) assigned to an event a such that if VC(a) < VC(b) for some event b, then event a is known to causally precede event b

•Vector clocks are constructed by letting each process Pi maintain a vector VCi with the following two properties: 1. VCi [ i ] is the number of events that have occurred so far at Pi. In other words, VCi [ i ] is the local logical clock at process Pi. 2. If VCi [ j ] = k then Pi knows that k events have occurred at Pj. It is thus Pi’s knowledge of the local time at Pj.

•If there are, 3 processes P1 , P2 , P3 ; • Then for process P1 vector clock VC1 = [1, 0, 0] represents; there is 1 event in P1 , 0 in P2 , and 0 in P3 at that instance. • Similarly, for process P2 vector clock VC2 = [1, 1, 0] represents; there is 1 event in P1 , 1 in P2 , and 0 in P3 at that instance. • Similarly, for process P3 vector clock VC3 = [2, 1, 3] represents; there are 2 events in P1 , 1 in P2 , and 3 in P3 at that instance

```
Vector Clocks: Algorithm 
1. Initially all clocks are zero
 i.e., VCi= [0, 0, 0..,0]
  for each process Pi .
2. At each event,
   Pi executes; VCi [i] ← VCi [i] + 1 (i th element of its vector clock is incremented by 1) 
3. When process Pi sends a message m to Pj , ith element of Pi ’s vector clock is incremented by 1, and it sets m’s (vector) timestamp ts(m) equal to VCi . VCi [i] ← VCi [i] + 1 ts(m) = VCi
4. Upon the receipt of a message m process Pj increments the jth element of its vector clock by 1 and sets clock accordingly: VCj ← max{VCj , ts(m)} VCj [j ] ← VCj [j] + 1 (j th element of its vector clock is incremented by 1)
```
![[Pasted image 20250822153844.png]]
![[Pasted image 20250822153954.png]]Mutual exclusion
•Mutual exclusion is a property of process synchronization which states that “no two processes can exist in the critical section at any given point of time”.

Token-based solutions •In token-based solutions, mutual exclusion is achieved by passing a special message between the processes, known as a token. •There is only one token available and who ever has that token is allowed to access the shared resource. •When finished, the token is passed on to a next process. •If a process having the token is not interested in accessing the resource, it passes it on.
![[Pasted image 20250822154125.png]]
![[Pasted image 20250822154141.png]]
![[Pasted image 20250822154155.png]]
Permission based approach
A process wanting to enter the critical section/shared resource first requires permission of other processes.
![[Pasted image 20250822154241.png]]
![[Pasted image 20250822154257.png]]