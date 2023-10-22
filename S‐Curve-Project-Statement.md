# Introduction

Over the years, many people have attempted to implement an S-Curve or limited jerk trajectory planner into LinuxCNC. The only fully successful implementation that I'm aware of was built by Micges (1). Unfortunately, this attempt predates the look-ahead functionality of the current trapezoidal trajectory planner built by Rob Ellenberg (2). While the current trapezoidal trajectory planner was perfect at the time, as technology has progressed so has the need for an s-curve planner in LinuxCNC, even for small hobbyist router machines.

I believe that the reason that so many other attempts have failed is that they were primarily the projects of individuals. Just understanding the existing code for the LinuxCNC trajectory planner is already a monumental task - and building a replacement one is yet even more daunting. RMU was able to develop a Smooth Planner that works very well by hacking onto the existing TP, but it is not yet the complete solution (3). Grotius has also made huge strides, and incorporated Ruckig (4), but even this attempt has more work that needs to be done (5).

That's why Grotius and I have decided to start this new project and leverage his existing codebase and what we can learn from the attempts of others to build a project that's more accessible for contributors with clean and documented code that can achieve our goal. Our draft outline is below - of course, this is subject to changes as we determine potentially better paths.

# Endstate

Our endstate is to develop an s-curve trajectory planner that incorporates lookahead and blending capabilities with a bare-minimum of three axes, although we of course hope to implement this for as many axes as can be feasibly achieved. We will incorporate the Ruckig library (licensed under MIT) to help us with this task. We anticipate that this trajectory planner may not implement all the functionalities of the existing trapezoidal trajectory planner (as an example, rigid tapping) - but we will implement as many as are possible to do. Since this is an additional trajectory planner and does not replace the existing one, LinuxCNC will not lose any capabilities as the trapezoidal trajectory planner will still be available.

# What we need

We need brainpower. It's unlikely that any of our individual efforts will be as successful as a team effort. Amongst the forum here we have more than enough knowledge and skill to achieve this - we are only lacking a 
place to document and centralize our efforts towards this goal. 

**What can you do?**
- Share your insights, your knowledge, and your (ideally constructive) criticisms to help us refine our roadmap, stepping stones, and overcome challenges
- If you are capable of tackling some of the issues that we will add to our to-do list, contribute code to the repository
- If you are familiar with some aspect of the trajectory planner code and can explain it so that other people can understand it, contribute to our documentation so that we can make it easier for other developers to contribute in the future

# Stepping Stones

## Project Home/Wiki

To streamline our efforts, we will establish a new GitHub repository. This will serve as our central hub for tracking our to-do items, addressing issues and squashing bugs, and managing pull requests. We will also build a place (Likely using GitHub wiki) to catalog the collective knowledge and build our documentation.

## Build System

To facilitate our project, we do want to make one potentially controversial change to LinuxCNC. We want to convert LinuxCNC to use CMake. There are number of advantages of this building and installation system over the existing Makefile system, not the least of which is that the existing Makefile is very nearly unreadable and difficult to decipher. Adding additional components to LinuxCNC is no small task as a result.

However, we recognize that it will potentially take some years until LinuxCNC (may) transition to this build system, so instead of reorganizing the entire structure of LinuxCNC, we will instead build a script that generates our CMake project from the existing LinuxCNC codebase. This way, we ensure that our branch can remain up-to-date with the ongoing enhancements and fixes of LinuxCNC.

## Documentation

For clarity and accessibility of the s-curve trajectory planner codebase, we intend to employ Doxygen to automatically generate documentation for the trajectory planner. The complexity of the trajectory planner code can't really be understated. By using this tool, we will make it easier for other developers to resolve issues and solve items on the to-do list.

While we're leaning towards Doxygen due to our familiarity with the tool, we remain open to feedback - perhaps there is a better method to incorporate our documentation within the existing LinuxCNC documentation or a more efficient approach.

# Roadmap

## Stage 1

In our initial phase (now) we are establishing a robust foundation. The script is challenging but possible, and the rest is relatively straightforwards - this system may be possible within a couple weeks.

- Set up our GitHub repository
- Build our documentation wiki to consolidate existing knowledge
- Develop our script that generates the CMake project

## Stage 2

Next, we will achieve some goals that should be easy given Grotius' existing codebase. Nevertheless, we anticipate to take several more weeks to accomplish this.

- Incorporate the codebase into simple_tp. This trajectory planner is used during manual mode activities like jogging.
- Gain any additional insights and resolve issues from simple_tp that assist with resolving the larger trajectory planner
- Build a small debugging toolkit - either leveraging HALShow/HALScope or an external tool that assists with solving issues that arise in the larger trajectory planner
- Build our relevant tests to ensure that the trajectory planner operates as expected after updates

## Stage 3

Finally (pending whatever other issues we uncover). This is by far the hardest and longest step, even with the existing codebase.

- Build the s-curve trajectory planner

# To wrap it up

I'm sure some of you are absolutely sick of hearing about S-curve, but I think that this collective effort represents our best chance of achieving it in such a way that the code is usable on a live machine without fear of errors resulting in unexpected behaviors and crashes.

# Extra Info

(1) Micges Trajectory Planner - https://github.com/LinuxCNC/linuxcnc/tree/micges/master/limited_jerk

(2) Rob Ellenberg discusses Trajectory Planner - https://www.youtube.com/watch?v=412N5A-N8Fc

(3) RMU's Trajectory Planner - https://forum.linuxcnc.org/38-general-linuxcnc-questions/34666-c2-smooth-velocity-profile and Github - https://github.com/rmu75/linuxcnc/tree/rs_qvp_2.9

(4) Ruckig Lib - github.com/pantor/ruckig

(5) S-Curve Thread, including Grotius' Trajectory Planner  - https://forum.linuxcnc.org/38-general-linuxcnc-questions/33459-linuxcnc-s-curve-accelerations and Github - https://github.com/grotius-cnc/linuxcnc/tree/main/cmake