# Services Booking Website

## Task 3 - Integrate Mock API

This project is a service booking website. In Task 3, a mock API is integrated instead of a real backend API.

## Mock API Used

- `mockGetServices()` - Loads the list of services
- `mockCreateBooking(booking)` - Submits the booking form

Both functions use JavaScript Promises with `setTimeout()` to simulate real API delay.

## Data Used

The service data is based on `practice-data.csv` fields:

- service_id
- name
- duration_min
- price
- available_slot

## Loading States

- "Loading services..." is shown while services are loading.
- "Booking..." is shown on the button while the booking is being submitted.

## Validation Cases

1. Empty name: If the name is empty, it shows "Name is required".
2. Invalid phone: If the phone number is not 10 digits, it shows "Enter a valid 10 digit phone number".
3. Past booking date: If the selected date is in the past, it shows "Booking date cannot be in the past".

## How to Run

Open `index.html` in a browser. Services will load from the mock API, and booking can be submitted using the form.
## Task 4 - Test and Deploy

### Live Demo
https://gnanasekars735-a11y.github.io/Services-Booking-Website/

The website is deployed using GitHub Pages from the main branch.

### Setup
No installation is needed. Open index.html in a browser, or use the live demo link above.

### API Contract
- mockGetServices() returns a Promise that resolves after 1 second with a list of services. Each service has service_id, name, duration_min, price, and available_slot.
- mockCreateBooking(booking) returns a Promise that resolves after 1 second with a success message and booking ID.

### Test Instructions
Open the live demo link and try booking with empty name, invalid phone number, and past date. Also test on mobile screen and using keyboard Tab key.

### QA Report

| Test Case | Expected Result | Observed Result | Evidence |
| --- | --- | --- | --- |
| Empty name | Show "Name is required" | "Name is required" error shown | Screenshot tested on live site |
| Invalid phone number | Show "Enter a valid 10 digit phone number" | Same error shown for short number | Screenshot tested on live site |
| Past booking date | Show "Booking date cannot be in the past" | Same error shown for past date | Screenshot tested on live site |
| Mobile layout | Page fits mobile screen without horizontal scroll | Services and form visible on mobile | Mobile screenshot |
| Keyboard navigation | Tab key moves focus through form fields | Focus moved from Name to Phone field | Tested on laptop |

### Known Limitations
- This is a mock API, so bookings are not saved in a real database.
- Booking data is lost after refreshing the page.
- Only basic validation is added for name, phone, and date.

