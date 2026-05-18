## **Meeting 1 – Sprint Planning**

**Date:** Week 9
**Type:** Sprint Planning Meeting

### **Attendance**

* Shang Guangkai (Scrum Master)
* Lin Letian
* Tao Binghe
* Hong Zhengyu
* Jin Chenyang

### **Agenda**

* Review Sprint 3 delivery
* Select final sprint backlog items
* Plan payment, discount, feedback, and release work

### **Discussion**

The team reviewed the Sprint 3 store reservation, scan ride, map, route, and admin management delivery. The final sprint was planned as the product completion stage. According to the roadmap, Sprint 4 should focus on discount system, user experience improvement, monitoring, and app launch readiness.

The team also reviewed the remaining backlog and decided to strengthen payment and customer support. Planned work included wallet balance, bank card binding, wallet recharge, card or wallet payment, student and senior discounts, frequent-user discounts, issue feedback, admin feedback handling, daily revenue statistics, and health checks.

Because Sprint 4 was the last sprint before acceptance, the team agreed to reserve time for regression testing, manual user testing, UI polishing, and final documentation.

### **Decisions**

* Sprint 4 will focus on final payment, discount, feedback, monitoring, and launch preparation
* Add wallet and bank card functions to support more realistic payment scenarios
* Update payment flow so returned bookings enter an awaiting-payment state before completion
* Add user feedback submission and admin feedback triage
* Prepare final test report and release documentation

### **Action Items**

* Shang Guangkai: manage final sprint scope and acceptance checklist
* Lin Letian: implement wallet, payment, discount, feedback, and UI improvement pages
* Tao Binghe: implement wallet, card, discount, feedback, daily revenue, and health-check APIs
* Hong Zhengyu: prepare regression tests for payment, wallet, discount, and feedback
* Jin Chenyang: update API documentation and organise final Wiki materials

---

## **Meeting 2 – Weekly Status Meeting**

**Date:** Week 9
**Type:** Status Meeting

### **Attendance**

All members present

### **Agenda**

* Progress updates
* Discuss payment and wallet integration
* Review risk areas for final sprint

### **Discussion**

Wallet and bank card work had started. The team discussed wallet summary, card binding, card number masking, recharge validation, and avoiding storage of full bank card numbers. Payment was updated to support both `CARD` and `WALLET`, and discount fields were added so that original amount, discount type, discount amount, and paid amount could be checked.

The team also discussed the changed return flow. Instead of directly completing an order when a scooter is returned, the booking should enter `AWAITING_PAYMENT`, and the user should complete payment separately. This made the final payment flow clearer and allowed both card and wallet payment methods.

Frontend work focused on making wallet, payment, and order status understandable to users. The main risks were insufficient balance, invalid payment method, repeated payment, and mismatched discount calculation.

### **Decisions**

* Keep card information masked in user-facing responses
* Use separate payment after return for both store pickup and scan ride orders
* Apply student, senior, and frequent-user discounts during payment calculation
* Add tests for balance shortage, invalid payment methods, duplicate payment, and discount amount consistency

### **Action Items**

* Tao Binghe: complete wallet, card, recharge, and payment calculation logic
* Lin Letian: connect wallet and payment UI to updated APIs
* Hong Zhengyu: write tests for wallet permissions, payment methods, and discounts
* Jin Chenyang: document Sprint 4 payment flow changes
* Shang Guangkai: check whether final delivery scope remains manageable

---

## **Meeting 3 – Pre-Release Review Meeting**

**Date:** Week 10
**Type:** Internal Review Meeting

### **Attendance**

All members present

### **Agenda**

* Review final feature integration
* Discuss user feedback and admin monitoring functions
* Prepare final user testing

### **Discussion**

The team reviewed the feedback issue workflow. Users could submit issues related to scooter faults, booking problems, payment problems, or other situations. Users could view their own feedback, while administrators could filter feedback, view high-priority issues, and update status and processing notes.

Admin functions were extended with daily revenue statistics and health-check endpoints. The team also added support for staff to create bookings for unregistered users, which improved the admin-side service scenario.

During manual user testing preparation, the team identified three usability or business risks: the map center button behavior on scan ride pages, confusing issue status display for ordinary users, and the semantics of Renew Ride versus Modify Period. These issues were marked for focused testing and fixing before final review.

### **Decisions**

* Prioritise bug fixes and user experience improvements before adding any new feature
* User-facing feedback status should be simple and understandable
* Renew Ride and Modify Period should have clearly separated meanings
* Run final user tests across normal users, student users, senior users, abnormal input cases, and administrators

### **Action Items**

* Lin Letian: polish scan ride map behavior and feedback status display
* Tao Binghe: verify renew and modify-period backend semantics
* Hong Zhengyu: run final manual user tests and regression tests
* Jin Chenyang: update final test report with discovered bugs and fixes
* Shang Guangkai: prepare final presentation and launch checklist

---

## **Meeting 4 – Sprint Review**

**Date:** Week 10
**Type:** Sprint Review Meeting

### **Attendance**

All members present

### **Agenda**

* Demonstrate final system
* Review Sprint 4 test results
* Confirm release readiness

### **Discussion**

The team demonstrated the final Green-go system. Users could register with email and customer type, book through stores, use scan ride, return scooters, pay by card or wallet, receive discounts, recharge wallet balance, and submit feedback issues. Administrators could manage scooters, stores, pricing, bookings, revenue, users, and feedback.

Sprint 4 testing covered wallet and bank cards, payment and discounts, awaiting-payment return flow, renew and modify-period behavior, unregistered-user booking, feedback handling, daily revenue, health checks, permissions, and final user tests. Manual user testing also confirmed fixes for scan ride map centering, feedback status display, and Renew Ride / Modify Period behavior.

The team concluded that the main business flow was complete and stable enough for acceptance. Remaining work was mainly documentation polishing and final presentation preparation.

### **Decisions**

* Sprint 4 delivery is accepted as the final release candidate
* The system is ready for acceptance demonstration
* Final documentation should include API documents, test report, meeting records, and personal/team reports
* Known critical bugs have been fixed before launch preparation

### **Action Items**

* Shang Guangkai: finalise acceptance presentation and release summary
* Lin Letian: complete final UI checks and demo preparation
* Tao Binghe: confirm backend tests and production-ready configuration
* Hong Zhengyu: finalise test report and regression evidence
* Jin Chenyang: complete Wiki documentation and meeting records
