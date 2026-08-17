---
title: Method inlining in Java
description: >-
  Describe inline approach for runtime JVM optimisation.
author: kyrylrybkin
date: 2022-11-14 20:55:00 +0800
categories: [Software development]
tags: [java]
pin: true
media_subpath: '/assets/posts/inlining'
---
## What method inlining is?
```=============================================================================================
 PHASE 1: MARKET DATA & STRATEGY (Sharded by Symbol: e.g., BTC/USDT)
=============================================================================================
  [Exchanges] ---> [Socket Receiver] ---> [MD Ingest Disruptor] ---> [Normalizer Thread]
                                                                            |
                                +-------------------------------------------+
                                |
                                v
                   [ SYMBOL SHARD DISRUPTOR ]
                                |
                  +-------------+-------------+
                  |                           |
                  v                           v
          Order Book Thread           Strategy Engine Thread
         (Builds Top of Book)      (Runs Algos, Generates Signals)
                                              |
==============================================|==============================================
 PHASE 2: RISK, EXPOSURE & OMS (Sharded by Account ID / Strategy ID)
==============================================|==============================================
                                              | (New Order Intent)
                                              v
                              [ CORE EXECUTION & RISK DISRUPTOR ]
                                              |
                  +---------------------------+---------------------------+
                  |                           |                           |
                  v                           v                           v
          1a. Journaler               1b. Pre-Trade Risk          1c. Exposure Control
            Thread                       Thread                      Thread
      (Writes Intent to WAL)       (Fat-finger, max size)      (Reserves Buying Power)
                  |                           |                           |
                  +---------------------------+---------------------------+
                                              |
                                     [ SEQUENCE BARRIER ] (Wait for 1a, 1b, 1c)
                                              |
                                              v
                                        2. OMS Thread 
                        (Updates Order State, Assigns internal ID)
                                              |
==============================================|==============================================
 PHASE 3: EGRESS & POST-TRADE (Network Boundary & Position Management)
==============================================|==============================================
                                              |
                                              v
                                    [ EGRESS DISRUPTOR ] 
                                              |
                                              v
                                      Egress Adapter Thread
                                      (Translates to FIX/WS)
                                              |
                                              v
                                        [ Exchange ]
                                              | (Trade Fill / Execution Report)
                                              v
                                    [ INGRESS DISRUPTOR ]
                                              |
                  +---------------------------+---------------------------+
                  |                           |                           |
                  v                           v                           v
            1. Journaler                  2. OMS Thread              3. Exposure Thread
            (Logs Fill)               (Marks Order 'Filled')      (Updates Real Position)
                  |                           |                           |
                  +---------------------------+---------------------------+
                                              |
                                              v
                                      4. Strategy Engine
                          (Receives Fill, adjusts hedging logic)
```
                          
### References
1. "Optimizing Java: Practical Techniques for Improving JVM Application Performance" Benjamin J Evans, James Gough, Chris Newland.
2. "Java Performance : In-depth Advice for Tuning and Programming Java 8, 11, and Beyond"  Scott Oaks.
3. ["Java HotSpot VM Options"](https://www.oracle.com/java/technologies/javase/vmoptions-jsp.html)
