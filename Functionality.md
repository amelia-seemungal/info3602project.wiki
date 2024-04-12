# Custom Post types, Custom Fields, Relationship:
#### Soap
* -Custom Field: Main Fragrance, Main Ingredient
* -Relationship: Related Fragrances, Related Ingredients
#### Candle
* -Custom Field: Main Fragrance, Main Ingredient
* -Relationship: Related Fragrances, Related Ingredients 
#### FAQs (Frequently asked questions)
* -Question, Answer
#### Testimonial
* -Reviewer Name, Review/Testimonial, Rating
#### Our-process
* -Custom Filed: Amazon
#### Ingredient
* -Custom Filed: Video Source


# Interactive Features

#### 1. Quiz Using Chained Quiz Plugin
This quiz primarily consists of true or false questions related to candle and soap facts. Initially, our intention was to create a BuzzFeed-style quiz, offering image-based choices. However, accessing this feature required purchasing the Pro version. Consequently, we implemented a less elaborate quiz using the Chained Quiz plugin. Access to this quiz is limited to registered users who are logged in.

#### 2. Chat Bot
We introduced a character named Chatty Catty to gather user feedback about the site and products, as well as their preferences regarding our business. Each response is collected and forwarded to the creator's email.

* Login and sign-up functionalities were implemented using the Ultimate Member plugin.
* The Contact Us page features two forms: one for sending messages and another for subscribing to a box. Both forms were created using WP Forms.
* Comments are enabled on the Fragrance Notes page and the Customer Appreciation (testimonials) page.

# User Roles/Permissions:
We utilized the Members plugin to configure user roles and permissions:

* **Content Manager:** This role is empowered to edit and remove posts/pages, manage the dashboard, and upload media files.
* **Analytics Manager:** This role includes permissions to edit and remove posts/pages, upload media files, create and delete forms, and install plugins.
* **Customer Care/Service:** Users assigned to this role can moderate and read posts and comments, delete/publish/edit forms, and remove users.

# Queries
* Testimonial_query:
This query is designed to fetch testimonials from a testimonial post type. It extracts the reviewer's name, comment, and image from custom fields within the post type. The retrieved information is then formatted and displayed on the testimonial page following a specific template. Additionally, CSS styling is applied to customize the appearance, and custom pagination is implemented to display a manageable number of testimonials per page, avoiding overwhelming the user.

* Ingredients_query:
This query retrieves posts from an ingredients post type and utilizes the built-in content section to include infographics. It also incorporates a custom field for a video source, allowing users to link YouTube videos for additional information. The query formats and presents this URL alongside the infographic. Custom pagination is included to show one infographic per page, and the page's customization is intentionally minimal to enhance user retention, focusing on clear and concise presentation.

* FAQ_query:
The FAQ query fetches questions and answers from a custom post type. It retrieves this information from custom fields and displays it on the FAQ page using a predefined template. CSS styling is applied to present the content within a styled box. The query is optimized to display 20 questions per page, striking a balance between providing ample information to users while preventing overload.

* Process_query:
This query retrieves posts from a process post type and incorporates infographics using the built-in content section. It also includes a custom field for Amazon links related to the process, which are presented in a readable format alongside the infographic. Similar to other queries, custom pagination is implemented to show one infographic per page, and the page's customization is kept minimal for improved user retention.

* Candle_query:
Designed to retrieve posts from a candle post type, this query includes a thumbnail-sized image and custom fields for main fragrance and ingredient. It establishes a relationship with the ingredients post type and fragrance notes page, displaying relevant links and information. Custom CSS styling is applied to enhance the presentation of each post and its associated details.

* Soap_query:
Similar to the Candle_query, this query fetches posts from a soap post type and includes thumbnail images and custom fields for fragrance and ingredient. It also establishes relationships with the ingredients post type and fragrance notes page, displaying links and information accordingly. Custom CSS styling is applied to ensure a visually appealing display of each post and its associated details.