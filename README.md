# Scholarship Document Helper

## Problem
Who is affected, and what specifically breaks down for them today?
- Most college students face information overload when trying to manage multiple scholarships all at once. It can also be a time-consuming process when student scholarship information is kept or found in different places, which can lead to missed opportunities and lost funding.

## AI Capability
Which lab capability addresses the failure point, and why does it fit?
- Text Generation : When pasting heavy blocks of text from different scholarship webpages, Gemini can pull deadlines, award amounts, and requirements into an organized timeline of tasks 


## Workflow 
What goes in, what does the AI do, what comes out, and who acts on the output? Provide screenshots to make it more visual.

- Scholarship Information collection:
Allows users to input details about scholarships one at a time. While the notebook organizes them into a single scholarships list. 
- Personalized AI Scholarship Plan: 
The AI extracts and compares the list information based on rewards, requirements, and deadlines. 
Then the AI creates  a  single organized timeline by  scheduling  tasks based on how long they may take or how close the deadlines are. 
The Ai will also check for missing information (like past deadlines) and flag them for the user to review instead of making up information. 


## Edge Case Test
We tested our scholarship planner with a sample application that required certified mail and was due the next day at 5 p.m. The listing didn’t say whether the application had to be postmarked or received by that time. Gemini still put mailing at the top of the timeline. A student could follow that plan, mail the application before 5 p.m., and miss the deadline if the scholarship office needed to receive it by then.

We decided to flag unclear mailing deadlines as Needs Verification and leave the mailing task out of the timeline until the student confirms the rule. In our local retest, the revised rule held back the sample application and let a scholarship with a clear online deadline proceed to the planning step.

## Oversight and Tradeoff 
Where does human review occur? What can be a tradeoff using AI capability in your system (vs. human work)?

- Human review occurs after the scholarship summary and timeline are created. The student must confirm that the  deadlines, award amounts, and requirements are accurate by checking the official scholarship website or application portal.

- Human review is especially important when:
  - A deadline has already passed.
  - The information contains conflicting dates.
  - A requirement is missing or unclear.
  - The scholarship appears more than once.
  - The submission instructions involve physical mail or official documents.
One tradeoff is that AI can organize information much faster than a person, but it may misunderstand unclear wording or incorrectly interpret dates. The system saves time, but it cannot replace the student’s responsibility to verify important scholarship information. A missed deadline or incorrect requirement could result in lost funding, so the final decision should always remain with the student.

**ANSWER ALL THESE SUB HEADINGS BEFORE SUBMITTING**
