# Building TAMU Schedule Helper

Would I take an 8 a.m. class over the same class at 11? It depends on who’s teaching. In one of the views where I actually pick sections, Aggie Schedule Builder didn’t even have an instructor column.

## What I wanted to know

If a professor has a 4.8 on RateMyProfessors, I want to know whether that came from three reviews or three hundred. I also want to know which class those students took. Someone who’s great at teaching a small elective might run a very different freshman lecture.

That’s why I put the review count and a link to the reviews alongside the grade history from Anex. The reviews can tell me how often a professor gives feedback. Anex shows how past sections of this particular course went, including how many students dropped it. Two sections can have similar GPAs even if a lot more people dropped one of them.

## Finding the instructor

The section picker did have a course reference number, or CRN, for each row. Schedule Builder was already sending the browser the instructor’s name along with that number. I used the CRN to put the name back on the page.

Then every section on the Current Schedule page said “no grades.” The connection test passed. The script [never asked Anex for the grades](https://github.com/Bean0-0/tamu-schedule-helper/commit/a4d4b7db5164f6e85c4b0739ed1e2506b3af3785). That page sent a plain list of sections, and my code only knew how to find them inside a larger object.

Once I let the script look through the whole response, it found a professor named “Instructor” teaching “Subject Course.” It had picked up the table headings. Now I check that the CRN, subject, and course number look like real values.

## When two people have the same initials

Say Schedule Builder lists Alex Lee and Avery Lee. Even when RateMyProfessors had both full names, my script picked the first Lee whose first name started with A. Then it saved that result for a week under a key the two of them shared.

Now I compare full names first and cache Alex and Avery separately. If two profiles match equally well, the script shows “no RMP.” Anex sometimes gives me just “LEE A.” When I know both Lees teach the same course, I label the course average “avg” so it’s clear it covers more than one instructor.

## How two different names got the same grades

I could reproduce a similar bug with two people who didn’t share a single initial. The [schedule generator](https://github.com/Bean0-0/tamu-schedule-helper/blob/dbe12a575a5ecc13c2a6edf14bdacb05a7301804/tamu-schedule-helper.user.js#L816-L840) tries to save time by looking up each instructor once per course. This was how it checked whether it had already seen someone.

```js
const key = name + '|' +
  b.subject + '|' + b.number;
```

The catch is that `name` is an object. In a test with Alex Lee and Pat Smith teaching TEST 101, JavaScript turned both keys into `[object Object]|TEST|101`. Whichever instructor appeared first got their ratings and grades copied to both sections.

I [changed the key](https://github.com/Bean0-0/tamu-schedule-helper/commit/6e52d1c67815a60245c0e46dfd04a9eb93cd9d5c) to use the instructor’s name and the course. My test now runs the same two sections in both orders. Lee gets a 3.5 and Smith gets a 2.8 either way.
