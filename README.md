# Internship Case Study — IT Division, PT Arqom Technology Innovation

**Abid Nasrullah** · Electronics and Instrumentation, Universitas Gadjah Mada
**Role:** IT Intern, working under the Project Manager
**Focus:** Office network troubleshooting, employee portal mobile development, and a web-based Performance Review feature

> This is a sanitized case study. It describes problems, my role, and what I learned.
> It contains no company source code, no employee data, no server addresses,
> no credentials, and no internal documents. Screenshots, if added later,
> must use dummy data only.

---

## Overview

PT Arqom Technology Innovation is a machinery production and distribution
company based in Bantul, Yogyakarta. Its IT work is internal: keeping office
systems running and building tools for employees.

My internship moved through three connected problems, in this order:

1. **Office Wi-Fi** that could not keep up with a growing team.
2. **A mobile employee portal** in its early development stage.
3. **A web Performance Review feature** for employee performance management.

The thread connecting all three: internal tools only help when the
infrastructure under them works, the interface is understandable, and the
people using them trust the system.

---

## 1. Office Wi-Fi Troubleshooting

### Problem

The office had grown to roughly 60 employees and interns, most carrying more
than one connected device, typically a laptop and a phone. The existing Wi-Fi
equipment came from a home-class 500 Mbps gamer package, not business-grade
hardware. It could not handle that many simultaneous clients, so the network
became slow and unreliable for daily work.

### My role

- Analyzed the symptoms and likely causes: client count per access point,
  device density, and the limits of home-class equipment in an office setting.
- Proposed upgrading the Wi-Fi equipment to hardware sized for the actual
  number of users and devices.
- Helped configure the upgraded equipment for office use.

### What I learned

Bandwidth is not the same as capacity. A fast internet package does not help
if the access point cannot serve dozens of clients at once. Sizing
infrastructure starts from counting real users and devices, not from the
number printed on the package.

---

## 2. Mobile Employee Portal Development

### Problem

The company was developing a mobile version of its employee portal website,
so employees could reach internal services from their phones. The early stage
was built by a teammate; several parts still did not match the expected
behavior and needed evaluation and finishing work.

### My role

- Joined the development after the initial stage and helped work through the
  parts that were evaluated as not yet matching expectations, through to
  completion of that stage.
- Tested flows on real devices and in browser-based previews, checked screens
  against the website version, and reported defects with reproduction steps.
- Worked in a shared team codebase with code review and staged fixes rather
  than isolated solo development.

### Stack

Flutter for the mobile app, REST APIs for communication with the portal
backend, Git and GitHub for team collaboration.

### What I learned

A mobile port is not a copy of a website. Screen size, session handling,
loading states, and error messages all behave differently, and users judge
the app by those details. Careful QA, writing down exactly how a bug happens,
is as valuable as writing the fix.

---

## 3. Web Performance Review Feature

### Problem

The employee portal website needed a structured Performance Review feature,
modeled on established HR platforms, so goals and reviews could be managed in
one place instead of scattered documents. The feature had to be added without
removing or breaking the existing performance modules employees already used.

### My role

- Built additive Performance Review pages and menus on the portal website,
  keeping existing modules intact.
- Implemented the feature in reviewed slices: routes, controllers, views, and
  menu entries, each checked before moving to the next slice.
- Verified pages visually and checked that new menus appeared only for the
  intended user roles.

### Stack

Server-rendered web pages with a PHP framework, HTML, CSS, and JavaScript,
developed in small reviewed increments.

### What I learned

Additive change is a discipline. In a live internal system, the safest feature
is one that can be added, checked, and if necessary removed without disturbing
what already works. Small slices with verification beat one large rewrite.

---

## Skills Demonstrated

- Network troubleshooting and capacity reasoning for office Wi-Fi
- Flutter mobile development and device-based QA
- Web feature development in a live internal system
- Git-based team collaboration, code review, and staged delivery
- Writing clear defect reports and internship documentation
- Honest scoping: separating dummy/demo work from production systems

## Honest Notes

- This was team work. I was an intern contributor, not the sole author of the
  portal systems, and this case study does not claim otherwise.
- Development was AI-assisted, as is common in modern teams; my responsibility
  was understanding, testing, and verifying what shipped.
- A separate dummy project, Arqom One Next Generation, was used for learning
  and demo purposes and was never a production system.

## What I Would Do Next

- Add dummy-data screenshots and a short demo video of the dummy project.
- Publish a small from-scratch recreation of one generic feature, such as a
  goals list, with invented data and no company code.
- Write up the Wi-Fi capacity analysis as a standalone technical note.

---

*Versi Bahasa Indonesia tersedia di [CASE-STUDY-ID.md](CASE-STUDY-ID.md).*
