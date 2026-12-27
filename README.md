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
