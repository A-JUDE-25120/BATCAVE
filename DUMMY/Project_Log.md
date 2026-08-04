
### 16/07: Design Trade-offs & Gearbox Progress

Not much to say except for a few key design trade-offs:

* **Parallel Linkage:** Implementing a parallel linkage dramatically decreases the torque requirements for the shoulder motor.
* **The Gripper:** It is more of a decorative feature than a functional tool. Since this project serves no real-world purpose other than looking cool, a basic servo will handle the gripper just fine.
* **Custom Design:** Modeling everything from scratch provides great CAD practice and will ultimately give me a better grasp of the massive uphill battle that is this arm's kinematics. 
* **Analysis:** The Analysis Document captures my handwritten, grossly rounded calculations for torque ratings, factors of safety, and other metrics. It is a cluttered mess, but it did the job. I have no intention of cleaning it up—if the arm manufactures and works well, I don't care anymore (at least for now).

**Challenges & Wins:**
Honestly, this took way longer than expected. The biggest hurdle was the power transmission for the gearboxes—achieving sufficient torque, even for modest design goals, was tough. Learning about and designing custom planetary and cycloidal drives from the ground up has definitely been my biggest achievement so far.

**Next Steps:**
I’m uploading the `.SLDPRT` files here and will keep them updated. I’ll also get started on a full SolidWorks assembly as manufacturing approaches.

---

### 26/7: Project Update & Pivots

*Status: Behind Schedule*

Production has officially hit a slump due to classic procrastination. I’m keeping the original Gantt chart intact as a permanent monument of shame.

    Budget & Parts: Total BOM cost comes out to roughly $150 AUD (minimum).

    Lead Time: Shipping is estimated at 2 weeks, so hardware assembly is officially pushed to late August.

Next Steps (Pivot to Software & Simulation):
Instead of waiting around, I’m shifting focus to the digital side of the project:

    System Architecture: Diving deep into ROS 2 nodes, topics, and overall software design.

    CAD Refinement & URDF Export: Cleaning up the SolidWorks assembly to export it into URDF format for 3D physics simulation (RViz / Gazebo).

Not the original timeline, but hey—it’s my holiday break.

---

### 5/8: Starting of Manufacturing

*Status: Back to Work*

**Target Completion:** September 30, 2026  

* **Manufacturing Kickoff:** Manufacturing has officially begun! Further CAD/assembly iterations will depend heavily on real-world fitment and print tolerances.
* **Assembly Goal:** Finalizing the initial CAD assembly by the end of the week.
* **3D Printing & Build:** With all parts ordered, the goal is to print and assemble most (if not all) of the physical arm over the next two weeks.

* **ROS Journey:** Officially started **MTRX3760**, which marks the formal beginning of the ROS 2 integration for this project.
* **System Architecture:** Once the CAD assembly is complete, I'll complete a full Object-Oriented Design (OOD) phase before jumping back into the codebase. 
* **Electronics:** Kept minimal and straightforward for this phase, keeping the primary focus on mechanical fitment and software control loops.

*Fingers crossed for smooth printing and no further setbacks!*

---