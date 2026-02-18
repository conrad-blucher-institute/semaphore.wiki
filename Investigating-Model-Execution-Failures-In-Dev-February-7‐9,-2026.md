# **Semaphore Development Environment Analysis**
Created from this google doc: [dev_analysis_02-09-2026](https://docs.google.com/document/d/1pAdRR95mx6QZYKwPxT07Sxzcfoek3pYJ/edit?usp=sharing&ouid=101272362728836938247&rtpof=true&sd=true)

*February 7-9, 2026*

Analysis Period: February 7, 2026 12:00 AM \- February 9, 2026 5:00 PM

## **Executive Summary**

The development environment shows a 97.85% success rate across 6,777 model executions, with 146 failures requiring attention. The analysis reveals three critical issues:

* **MAGNOLIA TRANSFORM CRISIS: magnolia\_transform\_48 has a 0% success rate (65/65 failures)**  
* **LIGHTHOUSE DATA SOURCE: New failure source causing 44% of all failures**  
* **SEMAPHORE INTERNAL PREDICTIONS: Missing data affecting transform models**

## **Overall Statistics**

| Total Executions | 6,777 |
| :---- | :---- |
| **Successful** | 6,631 |
| **Failed** | 146 |
| **Success Rate** | 97.85% |
| **Failure Rate** | 2.15% |

## **Failure Analysis**

### **Failure Reasons Breakdown**

| missing\_data | 98 (67%) |
| :---- | :---- |
| **stale\_data** | 48 (33%) |

### **Failures by Data Source**

| LIGHTHOUSE | 64 (44%) |
| :---- | :---- |
| **SEMAPHORE** | 54 (37%) |
| **NOAATANDC** | 27 (18%) |
| **NDFD\_JSON** | 1 (\<1%) |

**Models with LIGHTHOUSE or NOAATANDC failures.** 

| Model Name | Runs | Success % | Fails | Data Source(s) | Failure Reason(s) |
| :---- | :---: | :---: | :---: | :---- | :---- |
| **magnolia\_transform\_48** | 65 | 0.0% | **65** | LIGHTHOUSE (47, 72%), SEMAPHORE (18, 28%) | stale\_data (47, 72%), missing\_data (18, 28%) |
| **magnolia\_transform\_12** | 65 | 50.77% | **32** | SEMAPHORE (18, 56%), LIGHTHOUSE (14, 44%) | missing\_data (32, 100%) |
| 96hr\_VirginiaKey\_wl | 65 | 93.85% | **4** | NOAATANDC (3, 75%), NDFD\_JSON (1, 25%) | missing\_data (3, 75%), stale\_data (1, 25%) |
| 72hr\_VirginiaKey\_wl | 65 | 95.38% | **3** | NOAATANDC (3, 100%) | missing\_data (3, 100%) |
| ar\_inundation\_apr\_24h | 65 | 96.92% | **2** | NOAATANDC (2, 100%) | missing\_data (2, 100%) |
| pi\_mlp\_surge\_48h | 65 | 96.92% | **2** | NOAATANDC (2, 100%) | missing\_data (2, 100%) |
| ar\_inundation\_apr\_48h | 65 | 96.92% | **2** | NOAATANDC (2, 100%) | missing\_data (2, 100%) |
| ar\_inundation\_apr\_12h | 65 | 96.92% | **2** | NOAATANDC (2, 100%) | missing\_data (2, 100%) |
| rp\_S2S\_surge\_72h | 64 | 96.88% | **2** | NOAATANDC (2, 100%) | missing\_data (2, 100%) |
| rp\_S2S\_surge\_48h | 65 | 96.92% | **2** | NOAATANDC (2, 100%) | missing\_data (2, 100%) |
| pi\_mlp\_surge\_72h | 65 | 96.92% | **2** | NOAATANDC (2, 100%) | missing\_data (2, 100%) |
| 48hr\_VirginiaKey\_wl | 64 | 98.44% | **1** | NOAATANDC (1, 100%) | missing\_data (1, 100%) |
| magnolia\_12 | 64 | 98.44% | **1** | LIGHTHOUSE (1, 100%) | missing\_data (1, 100%) |
| nj\_mlp\_surge\_24h | 44 | 97.73% | **1** | NOAATANDC (1, 100%) | missing\_data (1, 100%) |
| nj\_mlp\_surge\_12h | 44 | 97.73% | **1** | NOAATANDC (1, 100%) | missing\_data (1, 100%) |
| magnolia\_24 | 64 | 98.44% | **1** | LIGHTHOUSE (1, 100%) | missing\_data (1, 100%) |
| magnolia\_48 | 64 | 98.44% | **1** | LIGHTHOUSE (1, 100%) | missing\_data (1, 100%) |
| pi\_mlp\_surge\_24h | 65 | 98.46% | **1** | NOAATANDC (1, 100%) | missing\_data (1, 100%) |
| pi\_mlp\_surge\_12h | 65 | 98.46% | **1** | NOAATANDC (1, 100%) | missing\_data (1, 100%) |
| nj\_mlp\_surge\_72h | 44 | 97.73% | **1** | NOAATANDC (1, 100%) | missing\_data (1, 100%) |
| nj\_mlp\_surge\_48h | 44 | 97.73% | **1** | NOAATANDC (1, 100%) | missing\_data (1, 100%) |

## **Critical Issues & Recommended Tickets**

### **ISSUE \#1: Magnolia Transform Models**

**Impact: 115 failures (78.8% of all failures)**

**magnolia\_transform\_48** 

* Status: 0% success rate (0/65 successful)  
* Primary Issue: Stale LIGHTHOUSE data (47) \+ Missing SEMAPHORE data (18)

**magnolia\_transform\_12**

* Status: 50.8% success rate (33/65 successful)  
* Primary Issue: Missing SEMAPHORE (18) \+ LIGHTHOUSE (14)

**magnolia\_transform\_24** 

* Status: 72.3% success rate (47/65 successful)  
* Primary Issue: Missing SEMAPHORE data (18)

### **Recommended Tickets**

**TICKET 1: Investigate LIGHTHOUSE Data Source** 

* Impact: 64 failures (44% of total)  
* What is going on with thissssss 🎶  
* Three potential fixes  
* 1\. Rethink Absolute value… nah \-\> add comment about britalness  
* 2\. Change lighthouse to set generated time to now time for predicted values  
* 

**TICKET 2: Fix Magnolia Transform LIGHTHOUSE Staleness**

* Impact: magnolia\_transform\_48 has 0% success rate  
* Action: Review and adjust staleness thresholds for LIGHTHOUSE inputs

**TICKET 3: Investigate Magnolia Transform Missing SEMAPHORE Data**

* Impact: 54 failures across all transform models  
* I fear this is due to Lighthouse issues for the base magnolia models, ticket below. Whenever the base models have one failure we have to wait until there's a full uninterrupted 12 hour run before we can run the transforms again.


**TICKET 4: Monitor LIGHTHOUSE Integration for Base Magnolia Models**

* Impact: 3 failures (1 per base magnolia model)

**TICKET 5: Investigate NOAATANDC 01:00 UTC Data Gap**

* Impact: 27 failures, primarily at 01:00 UTC

## **Key Insights**

* **NDFD issue from previous report is FIXED \- only 1 failure (was 58\)**  
* Overall system reliability improved \+1.21% compared to previous analysis  
* LIGHTHOUSE is a new data source requiring immediate attention  
* Failure type shifted from stale\_data (94%) to missing\_data (67%)  
* 84 models maintain perfect 100% success rate

## **Summary**

The development environment shows improved overall performance with excellent resolution of the NDFD staleness issue. However, LIGHTHOUSE integration and magnolia\_transform models require immediate attention. The shift from stale\_data to missing\_data suggests threshold fixes revealed underlying data availability problems.