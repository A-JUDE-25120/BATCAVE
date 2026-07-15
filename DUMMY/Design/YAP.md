## Design

### 16/07: Design Trade-offs & Gearbox Progress

Not much to say except for a few key design trade-offs:

* **Parallel Linkage:** Implementing a parallel linkage dramatically decreases the torque requirements for the shoulder motor.
* **The Gripper:** It is more of a decorative feature than a functional tool. Since this project serves no real-world purpose other than looking cool, a basic servo will handle the gripper just fine.
* **Custom Design:** Modeling everything from scratch provides great CAD practice and will ultimately give me a better grasp of the massive uphill battle that is this arm's kinematics. 
* **Analysis:** This document captures my handwritten, grossly rounded calculations for torque ratings, factors of safety, and other metrics. It is a cluttered mess, but it did the job. I have no intention of cleaning it up—if the arm manufactures and works well, I don't care anymore (at least for now).

**Challenges & Wins:**
Honestly, this took way longer than expected. The biggest hurdle was the power transmission for the gearboxes—achieving sufficient torque, even for modest design goals, was tough. Learning about and designing custom planetary and cycloidal drives from the ground up has definitely been my biggest achievement so far.

**Next Steps:**
I’m uploading the `.SLDPRT` files here and will keep them updated. I’ll also get started on a full SolidWorks assembly as manufacturing approaches.

---
