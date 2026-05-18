## **Meeting 1 – Sprint Planning**

**Date:** Week 5 Weekend
**Type:** Sprint Planning Meeting

### **Attendance**

* Shang Guangkai (Scrum Master)
* Lin Letian
* Tao Binghe
* Hong Zhengyu
* Jin Chenyang

### **Agenda**

* Review feedback from Sprint 1
* Select Sprint 2 backlog items
* Plan short-sprint priorities and task allocation

### **Discussion**

The team reviewed the Sprint 1 MVP and agreed that the next priority was to make the rental process more complete and manageable. Based on the development roadmap, Sprint 2 would focus on vehicle management and order changes, including scooter availability, order cancellation, booking extension, and improved order lifecycle handling.

The backend scope was defined around booking lifecycle closure, scooter status linkage, coordinate support for scooter locations, and basic admin-side operational data. The team also discussed weekly revenue statistics so that administrators could view income by hire option.

Because Sprint 2 was shorter than other sprints, the team agreed to avoid large UI redesigns and focus on making the main workflow stable: create booking, activate booking, renew or modify booking, finish booking, generate payment, release scooter, and update revenue data.

### **Decisions**

* Sprint 2 will focus on order lifecycle enhancement and vehicle availability management
* Implement order cancellation, booking renewal, hire-period modification, and finish-payment flow
* Add coordinate validation and location support for admin scooter management
* Add weekly revenue statistics for the admin side
* Keep the sprint scope limited because Week 6 is a short development sprint

### **Action Items**

* Shang Guangkai: coordinate short-sprint schedule and review backlog priority
* Lin Letian: update front-end order pages for renewal, cancellation, and order status display
* Tao Binghe: implement booking lifecycle APIs and scooter availability linkage
* Hong Zhengyu: design integration tests for order status changes and scooter release
* Jin Chenyang: update Wiki requirements and API documentation for Sprint 2

---

## **Meeting 2 – Sprint Review**

**Date:** Week 6 Weekend
**Type:** Sprint Review Meeting

### **Attendance**

All members present

### **Agenda**

* Demonstrate Sprint 2 functions
* Review testing results
* Identify issues for Sprint 3

### **Discussion**

The team demonstrated the enhanced order workflow. A user could create a booking, activate it, renew or modify the hire period where allowed, finish the booking, and complete payment. The system also updated scooter availability during booking and released the scooter after cancellation or completion.

Admin-side vehicle work was improved with coordinate handling and address/location support. Weekly revenue statistics were also prepared so that rental income could be viewed by hire option. Testing focused on status transitions, vehicle occupation and release, renewal conflict checks, coordinate validation, and the full `create -> activate -> renew -> finish` system chain.

Some complexity was found in order state design, especially around distinguishing renewal from hire-period modification. The team decided to carry this risk forward and revisit the semantics during later integration if the user-facing flow became confusing.

### **Decisions**

* Sprint 2 delivery is accepted as a short-sprint backend and integration enhancement
* Sprint 3 will expand the system into store-based reservation, QR scan riding, map-based scooter discovery, and route support
* Order state transitions should be regression-tested in later sprints
* Frontend and backend should agree on clearer status labels before the next demo

### **Action Items**

* Lin Letian: prepare UI flow for map, store reservation, and scan ride pages
* Tao Binghe: prepare backend model changes for store pickup and scan riding
* Hong Zhengyu: extend test plan for map, store, and QR scenarios
* Jin Chenyang: record Sprint 2 API and test outcomes in Wiki
* Shang Guangkai: prepare Sprint 3 backlog and integration milestones
