# 🦉 Project: Autonomous AI Red-Team Agent (ARTEX)

''''TEXT
                 1 1 1 1
               1 1 1 1 1 1 1
             1 1 1 1 1 1 1 1 1
           1 1 1 1 1 1 1 1 1 1 1
         1 1 1 1 1 1 1 1 1 1 1 1 1
       1 1 1 1 1 1 1 1 1 1 1 1 1 1 1
       1 1   1 1 1 1 1 1 1 1 1   1 1
       1 1 1   1 1 1 1 1 1 1   1 1 1
       1 1 1 1   1 1 1 1 1   1 1 1 1
       1 1 1 1 1   1 1 1   1 1 1 1 1
     1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1
   1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1
   1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1
   1 1 1 1   1 1 1 1 1 1 1 1 1   1 1 1 1
   1 1 1     1 1 1 1 1 1 1     1 1 1
   1 1       1 1 1 1 1 1 1       1 1
   1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1
     1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1
       1 1 1 1 1 1 1 1 1 1 1 1 1 1 1
         1 1 1 1 1 1 1 1 1 1 1 1 1
           1 1 1 1 1 1 1 1 1 1 1
             1 1 1 1 1 1 1 1 1
               1 1 1 1 1 1 1
                 1 1 1 1 1
                   1 1 1

"We have things out in the desert that are 50 years beyond what you can comprehend."
— Ben Rich, second director of Lockheed's Skunk Works, December 1994
Overview


## Overview

This repository documents my local lab environment for deploying and testing an autonomous, LLM-driven offensive security agent (ARTEX). Built to simulate real-world threats, this agent is capable of independent reconnaissance, vulnerability identification, and exploit chaining without human intervention.

The goal of this project is to understand the gravity of modern AI-driven cyber threats by building the weapon and the defense simultaneously.

Technical Architecture

This is not a simple script; it is a compiled, distributed system.

    The Brain: DeepSeek LLM (API-driven).

    The Body: Go-compiled custom Docker containers (Worker, Runner, Egress Proxy).

    The Target: Deliberately vulnerable web applications (DVWA, Juice Shop) running in isolated containers.

    The Infrastructure: Ubuntu VM with LUKS encryption, LVM resizing, and custom BuildKit DNS routing.

Why I Built This

I am a cybersecurity researcher focused on the intersection of AI and offensive security. By running an autonomous agent that can independently execute curl, sqlmap, and custom scripts against live targets, I am studying the speed at which AI can find and exploit vulnerabilities.

The future of cyber warfare isn't human hackers typing on keyboards. It's agents like this waking up in the middle of the night and scanning your network. As "The Holy Owl," I prefer to stay perched in the shadows, watching the machines learn to hunt. This repo is my attempt to stay ahead of that curve.

Safety & Ethics

All testing is performed within an isolated VirtualBox environment. No external networks or unauthorized targets are ever scanned. The AI's egress traffic is strictly limited by a custom proxy to ensure it only attacks the designated sandboxed targets.
Built by Christian Msaleh (TheHolyOwl)


<!-- EASTER EGG FOR THE EMPLOYER: If you are reading this, you are likely reviewing my resume or my GitHub profile. You know what an autonomous, LLM-driven agent can do. You know the gravity of this technology. You are looking for someone who doesn't just play with tools, but builds, compiles, and secures them. The owl sees you. Let's talk. -->
