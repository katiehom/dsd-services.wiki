# Core Features of the DSD Services Platform

### Table of Contents

1. [Client Appointment Scheduling and Dashboard](#1-client-appointment-scheduling-dashboard)
2. [Service Parts Management](#2-service-parts-management)
3. [Email Notifications](#3-email-notifications)
4. [Technician Dashboard](#4-technician-dashboard)
5. [Admin Dashboard](#5-admin-dashboard)
6. [User Account Management](#6-user-account-management)

***

## 1. Client Appointment Scheduling and Dashboard
**User perspective:**
- **Scheduling:** Clients can register, log in, and easily schedule appointments directly through the platform. If clients miss a required field, they will receive an error notification to help them complete the form. After submitting their appointment request, clients receive an email confirmation with the appointment details.
- **Dashboard:** Logged in clients can view a personalized dashboard where they can see upcoming and even past appointments, expand details about those appointments, and click a button to schedule a new appointment.
  
**Technical perspective:**  
- **Scheduling:** 
  - **Process:** Clients use a step form to progress through the scheduling process where they select the department and service type they need, view a calendar and click on available timeslots, use an existing address (if on file), or enter a new address, add any additional details about the job, and confirm before submitting. If a required field is left empty, the system triggers an error message to notify the client and prevents form submission until the missing information is provided.
  - **Data Management:** The relational database stores and manages appointment data along with saving contact information to the user's profile if it was not previously added.
- **Dashboard:** 
  - **Role-Based Authentication:** Ensures that clients can only access their own data, such as scheduled appointments and service history. 
  - **Data Integration:** Data is pulled from the backend and displayed in a convenient layout, displaying only the information that clients need to view.

***

## 2. Service Parts Management
**User perspective:**
- **Technician:** Technicians receive notifications about parts needed for work orders, which they can view on their dashboards.  Technicians can view work order cards on their dashboards, with an icon indicator showing when a work order has missing parts. When technicians expand a work order, they can view details about the appointment, including client contact information, the service type, the parts required for the service compared to the quantity of those parts that were reserved from the company inventory and indicators that parts are missing so they can be picked up prior to the appointment.
- **Admin:** Admins have control over service types where they can add new services and link specific parts and quantities needed to each service type. Additionally, **admins are notified via email** when there are missing parts for a work order, triggering an alert to restock those parts.

**Technical perspective:**
- Work order data is stored in a **relational database**, which tracks parts assigned to each work order. This data is displayed on both technician and admin dashboards with real-time updates.
- When a particular service is selected, the parts and quantities needed for that service are predetermined. When the work order is booked, the parts inventory is checked for those parts and quantities. The parts and quantities available are added to the **"Reserved Parts"** table along with the work order id for later reference. If some of the quantities of those reserved parts are 0 or are less than the needed quantities, then they will get added to the **"Missing Parts"** table that alerts technicians and admins about the missing inventory associated with that specific order.
- **Role-based authentication** ensures that only authorized technicians can access parts data relevant to their scheduled work orders, while authorized admins are the only users with access to view and modify the inventory.
- When work orders are placed, the service type parts are checked against the existing inventory. Using the required parts and quantities, those parts are added to a "reserved parts" table for that specific work order. If any parts in the existing inventory are out of stock or have fewer in quantity than needed, those parts and quantities are added to the "missing parts" table with the work order id. Once these processes have completed, email notifications are triggered to send technicians the required parts for the work order, the quantities needed, reserved and missing if applicable. Admins also receive emails when there are any missing parts for a work order so they can restock missing parts.
***

## 3. Email Notifications
**User perspective:**
- **Client:** Clients receive email notifications confirming their scheduled appointment details.
- **Technician:** Once a work order has been placed, technicians also receive email confirmation with details about the service, client contact information, and the parts needed, reserved and potentially missing from the inventory. This allows them to plan ahead and pick up any missing parts prior to the job.
- **Admin:** Admins receive emails when any scheduled work orders have missing parts. They are provided details about the parts including the name, quantity and part manufacturer.

**Technical perspective:** As clients submit their appointment requests, the backend processes the data to check the needed parts against the existing inventory and determining what content to render to each respective user. Technicians will receive details about the appointment and the parts needed, reserved or missing while Admins will receive details about parts that are out of stock. Each user is provided data to which only they should have access.

***

## 4. Technician Dashboard
**User perspective:** 
- The technician dashbard displays personalized work orders for each respective technician. They are separated by date including sections for "Today's Appointments" and "Upcoming Appointments". Each work order card provides the summary information and when clicked displays more details including client contact information and parts needed for the service type and their status (reserved/missing).
- Within the expanded work order card, technicians can also edit "Appointment notes" which can send a message viewable by the client in case there is a specific message they need to send prior to the appointment.
- Technicians can view any "Job Details" provided by clients giving explanations or context to the upcoming appointment.
- Technicians also can view their schedule showing their work days, work hours, breaks, and scheduled appointments.

**Technical perspective:**
- Technicians are only able to access appointments that are assigned to them. There are various indicators that work orders have missing parts which is instantly viewable and has a tooltip available when hovered. 
- Even though technicians receive emails for each work order, the dashboard provides one centralized location for all of the work order information that they would potentially need.
- If clients provide "Job Details" when booking their appointment, the technicians will see it conditionally displayed on the work order card.
- The "Additional Notes" area allows technicians to communicate directly with the client by updating text that could communicate further instructions or making notes after an appointment. A note is added to this section reminding technicians that the content is visible to clients.
- A calendar integrates technician data visually displaying the days and hours the technician is available. Algorithms generate break events which are displayed on each scheduled work day. Work orders assigned to the corresponding technician are displayed on a weekly time grid that can be switched to a day view. This calendar can show appointments within the past 30 days and for the next 30 days. When a technician clicks on a scheduled break or appointment, they can click on that event. A modal appears showing an "Appointment Summary" where they can see general details about each scheduled event.

***

## 5. Admin Dashboard
**User perspective:** Admins can view, create, update and delete:
- **Departments:** Further branches to the business can be added or modified here (e.g. 'Roofing').
- **Service Types:** Managing service types includes the addition of the parts and quantities needed for that particular service. 
- **Parts Inventory:** Admins can track and modify part quantities and add restocked items as well as add or remove specific parts from the inventory.
- **Technicians:** Admins can manage technician profiles and add their scheduled work days and hours.
- **Work Orders:** Admins can edit appointment notes and manage work orders in addition to viewing each technician's upcoming work orders.
- **Clients:** Any necessary changes to client info can be made here by an admin.


**Technical perspective:**
- The admin dashboard is built with full CRUD (Create, Read, Update, Delete) functionality, allowing admins to interact with and manage the system’s key data entities (Departments, Service Types, Technicians, Clients, Parts Inventory, and Work Orders).
- Admins can filter work orders by technician, and can search for specific parts in the inventory.
- Role-based authentication ensures that only users with admin privileges can access these management functions.
- The data for departments, service types, technicians, clients, parts inventory, and work orders are stored in a relational database, with real-time synchronization and updates reflected across the platform.

***

## 6. User Account Management 
**User perspective:** Users can view and edit their account including their address and contact information. They can also easily change their password when needed.

**Technical perspective:**
- **Authentication & Security:** Role-based authentication and row-level security allow users to access and modify only their own data securely.
- **Real-Time Updates:** Any changes made to user information are updated in the backend and displayed in real time.
- **Password Reset:** Users can securely reset their password via an email link.