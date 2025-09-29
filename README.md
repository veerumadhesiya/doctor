# doctor appointment project
We offer a wide range of medi-care services, from general checkups to advanced treatments, delivered by highly qualified doctors across multiple specialties. Our focus is on providing reliable, affordable, and patient-friendly care using modern medical facilities.
In doctor aointment  website there are home section about ,service and conatct.

✅ What to Use in the Home Section:
Headline / Title – Something short & strong (e.g., “Best Specialists”, “Your Health, Our Priority”).
Sub-Heading / Tagline – One sentence describing what makes your clinic special.
Short Description (2–3 lines) – Explain services in brief (appointments, treatments, quality care).
Call-to-Action Buttons – Example:
Book Appointment
View Departments
Hero Image / Illustration – Doctor, patient, or medical illustration.
(Optional) Quick Stats – e.g., 5000+ Patients Treated, 50+ Specialists, 24/7 Support.

✅sevice Section 
A short, professional paragraph (6–7 lines) under the title.
Smmarizes what your clinic offers: multiple specialties, expert doctors, modern facilities, and compassionate care.
Written in the same style as the Home section description: clear, concise, and welcoming.
Helps visitors quickly understand the value of your clinic’s services.

Individual Service Card

Each card includes:
Icon: Represents the service visually (tooth, lungs, brain, child, etc.).
Service Title: Short name of the service.
Optional Short Description: Explains what the service offers.
Hover Effect / Link: On hover, the card changes color or shows a “Learn More” link for additional details.
Cards are visually separated with rounded corners, shadows, and padding.

//..=====How API is used===..///

Axios for fetching
axios.get(URL) is used to send a GET request to the API endpoint.
Axios automatically handles the HTTP request and returns a promise with the response data.
String data in state
useState is used to store the reviews data in a variable reviews.
Another state loading tracks whether the data is still being fetched.
Fetching data on component mount
useEffect is used with an empty dependency array [].
This ensures the API is called only once when the component loads.
Handling the API response
The response from the API is accessed using res.data.data.
The setReviews function updates the component state with the fetched reviews.
setLoading(false) stops the loading state once data is retrieved.
Error handling
.catch is used to catch errors if the API fails.
Logs the error and stops the loading state to avoid indefinite loading.
Hover effects make them interactive and modern-looking.
