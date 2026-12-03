# SetWise: Making workout analytics match what actually happened

SetWise is a mobile workout journal built with Next.js, TypeScript, and Supabase. I wanted the finish summary to answer three simple questions: How long did this workout take? What did I lift? How many sets did I complete?

## The problem

Opening a workout could create a session before any lifting started. Using that timestamp for duration made time spent browsing look like workout time. I defined the product rule as the first explicit **Start workout** to the first **Finish**. Rest counts; browsing beforehand and sauna afterward do not.

## The decisions

- Keep the original start and finish through edits, retries, and reopening. Older sessions without an explicit start show **Not recorded**.
- Calculate weight from completed working sets and actual logged reps. Keep the finish screen scoped to that session; place the lifetime total in Profile.
- Keep cloud save status separate from finishing the workout locally.

## A worked example with invented data

A workout opened at 6:45, started at 7:00, and finished at 7:40 shows **40 minutes**. Two completed sets of 10 reps with a pair of 30 lb dumbbells contribute **1,200 lb** to that session. An unfinished set contributes nothing.

## How it was verified

The implementation added automated coverage for Start and Finish, retries and edits, reopening sessions, and weight calculations. The production repo and real workout history remain private. This case study reports the behavior and verification approach, not usage or impact metrics.
