## **Meeting 1 – Sprint Planning**

**Date:** Week 7
**Type:** Sprint Planning Meeting

### **Attendance**

* Shang Guangkai (Scrum Master)
* Lin Letian
* Tao Binghe
* Hong Zhengyu
* Jin Chenyang

### **Agenda**

* Review Sprint 2 outcomes
* Select Sprint 3 backlog items
* Plan store reservation, QR scan ride, and map functions

### **Discussion**

The team reviewed the Sprint 2 order lifecycle work and agreed that Sprint 3 should make the product closer to a real scooter rental system. According to the roadmap, the focus would move from basic booking and vehicle status management to store management, QR scan activation, and navigation/tracking.

The team discussed two rental modes: store pickup reservation and scan-to-ride scooters on the map. Store pickup required store list, store detail, inventory checking, reservation windows, pickup flow, lock/unlock, and return. Scan ride required map scooter list, scooter code recognition or manual input, start ride, lock/unlock, and return settlement.

Route planning was also discussed because users needed to find scooters visually on the map. The team agreed that route output should include distance, duration, and route points so that the frontend could display a useful navigation preview.

### **Decisions**

* Sprint 3 will implement store-based pickup reservation and scan-to-ride workflows
* User map should show available scan scooters with location information
* Add route planning from the user's position to a selected scooter
* Admin side should support store management and full scooter management
* Maintain JWT and admin permission checks from previous sprints

### **Action Items**

* Shang Guangkai: coordinate Sprint 3 milestones and cross-feature dependencies
* Lin Letian: build front-end pages for store reservation, map scooter list, and scan ride
* Tao Binghe: implement store, scan ride, route, lock/unlock, and return APIs
* Hong Zhengyu: prepare test cases for store inventory, QR scan, route planning, and permissions
* Jin Chenyang: draft Sprint 3 API documentation and update system design notes

---

## **Meeting 2 – Weekly Status Meeting**

**Date:** Week 7
**Type:** Status Meeting

### **Attendance**

All members present

### **Agenda**

* Progress updates
* Discuss frontend-backend integration blockers
* Confirm data fields for map and store flows

### **Discussion**

Backend work for store list, store detail, scooter list, and booking type separation was in progress. The team confirmed that bookings needed to distinguish `STORE_PICKUP` and `SCAN_RIDE`, because the two flows use different start times, pickup information, and return logic.

Frontend development started on the map and store pages. The map page required scooter markers, current user location, selected scooter information, and route preview. The store reservation page required appointment time, inventory display, and available pickup scooters.

The team identified several integration risks: inconsistent coordinate formats, unclear lock status labels, and uncertainty about when a store booking should become `IN_PROGRESS`. These points were clarified during the meeting.

### **Decisions**

* Use consistent longitude and latitude fields across store and scooter responses
* Store reservations will remain `RESERVED` until pickup succeeds
* Scan ride starts immediately after a valid available scooter is scanned or selected
* Lock and unlock should update scooter lock status without completing the order

### **Action Items**

* Tao Binghe: finalise booking status transitions for store pickup and scan ride
* Lin Letian: align frontend map fields with backend scooter and route responses
* Hong Zhengyu: add test scenarios for illegal coordinates and unavailable scooters
* Jin Chenyang: document enum meanings and response fields

---

## **Meeting 3 – Integration Review Meeting**

**Date:** Week 8
**Type:** Internal Review Meeting

### **Attendance**

All members present

### **Agenda**

* Review integrated user workflows
* Check admin management functions
* Identify remaining bugs before sprint review

### **Discussion**

The team tested the main Sprint 3 workflows together. Store reservation could create a reserved order, check available pickup scooters, pick up a scooter, lock or unlock it, and return it for settlement. Scan ride could start a ride from an available scooter, support lock/unlock during the ride, and calculate the amount after return.

Admin-side management had also expanded. Administrators could view and manage scooters, stores, pricing plans, and weekly revenue. The team confirmed that ordinary users should not access admin endpoints and that disabled legacy booking routes should not bypass the new workflow.

Some edge cases still needed attention, including store inventory shortage, attempting to pick up before the appointment window, scanning a maintenance scooter, and repeated payment attempts.

### **Decisions**

* Prioritise end-to-end stability over adding new visible features
* Keep old booking status endpoints disabled where they conflict with the new flow
* Prepare regression tests for permissions and cross-end status consistency
* Use Sprint 3 review to demonstrate both user-side and admin-side workflows

### **Action Items**

* Lin Letian: polish map, scan ride, and order detail display
* Tao Binghe: fix remaining store pickup and scan ride edge cases
* Hong Zhengyu: run integration tests for store, scan, payment, and admin permissions
* Jin Chenyang: update API examples and sprint review notes
* Shang Guangkai: organise final demo path for Sprint 3 presentation

---

## **Meeting 4 – Sprint Review**

**Date:** Week 8
**Type:** Sprint Review Meeting

### **Attendance**

All members present

### **Agenda**

* Demonstrate Sprint 3 delivery
* Review test results
* Plan Sprint 4 final enhancements

### **Discussion**

The team demonstrated a more complete rental system. Users could view map scooters, preview routes, start a scan ride, lock and unlock a scooter, return it, and pay. Users could also reserve scooters through stores, check pickup availability, pick up scooters, and complete the store-based rental flow.

The admin side demonstrated scooter management, store management, pricing plan management, and weekly revenue statistics. Testing covered authentication, map and route functions, store reservation, scan ride, lock/unlock, return settlement, payment, admin permissions, and disabled legacy APIs.

The team agreed that Sprint 4 should focus on final product completeness, including wallet and bank card support, discounts, feedback issue handling, daily revenue, user experience improvement, monitoring/health checks, and final release preparation.

### **Decisions**

* Sprint 3 delivery is accepted
* Sprint 4 will focus on payment enhancement, discount rules, feedback, final testing, and release readiness
* Wallet and discount features should be integrated into the existing payment flow rather than treated as separate demos
* Final sprint should include user testing across both customer and admin roles

### **Action Items**

* Shang Guangkai: prepare Sprint 4 final delivery plan
* Lin Letian: design wallet, feedback, and improved payment UI
* Tao Binghe: implement wallet, discount, feedback, and daily revenue backend changes
* Hong Zhengyu: prepare final regression and user test scenarios
* Jin Chenyang: update Wiki with Sprint 3 results and prepare final documentation structure
