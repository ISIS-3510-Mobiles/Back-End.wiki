# 1. How CAS and Smart Features generate Value 

EcoStyle’s revenue model is designed to generate value for both users and the platform through a combination of smart features and context-aware systems (CAS). By leveraging data-driven insights and real-time context, EcoStyle creates a more engaging and personalized shopping experience, while aligning with its core mission of sustainability and community.

The **smart features** play a key role in enhancing the user experience. For example, the **recently searched**, shows popular items in categories the user has recently browsed, making it easier to find what you’re looking for. This not only boosts conversions and sales but also ensures a steady stream of revenue through transaction fees. The **sustainability insights** feature adds value by showing users the environmental impact of their purchases, rewarding eco-friendly choices and building loyalty. Additionally, the **DIY suggestions** feature encourages creativity by providing ideas for upcycling second-hand finds, further engaging users and reinforcing the platform’s commitment to sustainability.

On the other hand, **context-aware system (CAS) features** make the app more responsive to your surroundings. For instance, the **location-specific recommendations** use GPS to suggest nearby second-hand events or sellers within the university community. This fosters a sense of trust and local connection, driving both engagement and transactions. The **notification system**, powered by CAS, also adapts to user behavior, sending relevant alerts—such as reminders for items left in the cart or battery-saving notifications when your phone is low on power. These features keep users engaged and ensure a seamless experience, even in real-time scenarios.

Together, these smart and CAS features help EcoStyle deliver a unique blend of functionality, sustainability, and community-driven value, contributing to its growth while enriching the user experience.

# 2. **UI/UX Design and Prototype Introduction**

Each team will implement the same six views, ensuring consistency across both platforms, Dart (Flutter) and Kotlin (Android). Below, you will find sections for each of the six views, with space for mockups, explanations of the design, and links to the corresponding code repository.

## **1. Login/Register View**

### **Dart Team**

| Login View | Register View |
|------------|---------------|
|<img width="499" alt="image" src="https://github.com/user-attachments/assets/145df883-ba75-411e-98af-4d60bb86310f">|<img width="501" alt="image" src="https://github.com/user-attachments/assets/ae3df232-e1a0-444a-89d0-0b2d9e2319fa">|



- [[GitHub Link Login]](https://github.com/ISIS-3510-Mobiles/Flutter/blob/login-register/ecostyle/lib/views/login_view.dart)
- [[GitHub Link Register]](https://github.com/ISIS-3510-Mobiles/Flutter/blob/login-register/ecostyle/lib/views/register_view.dart)

### **Kotlin Team**

![image](https://github.com/user-attachments/assets/6534dce8-f3ac-4395-aedf-33b56e7674be)
![image](https://github.com/user-attachments/assets/fd2c5984-0d99-4bf9-9fcb-b2447dcec940)

- [[GitHub Link Login]](https://github.com/ISIS-3510-Mobiles/Kotlin/blob/Auth/app/src/main/res/layout/activity_auth.xml)
- [[GitHub Link Register]](https://github.com/ISIS-3510-Mobiles/Kotlin/blob/Auth/app/src/main/res/layout/activity_register.xml)

**Description of the view:** The Login/Register view in EcoStyle is designed to streamline user access while maintaining a seamless and user-friendly experience. The login screen allows users to enter their email and password with clear fields, offering a distinct call-to-action button for signing in. Additionally, the view includes a "Sign Up" option, guiding new users to the registration form. The registration screen captures essential user information such as email, password, name, address, and phone number, which ensures that all relevant details are stored for a personalized experience. The contrast and color palette, which includes dark green and lime green for buttons, enhances readability and provides a clean, eco-friendly look in line with the app’s values.

### **Kotlin Team**
- **Upload Image:**  
- **Description of the view:**  
- **[GitHub Link]**

---

## **2. Profile View**

### **Dart Team**
 <img width="500" alt="image" src="https://github.com/user-attachments/assets/2cda1e69-e194-4856-a6d4-3f343f730cdd">


- [[GitHub Link Profile]](https://github.com/ISIS-3510-Mobiles/Flutter/blob/profile/ecostyle/lib/views/profile_view.dart)

### **Kotlin Team**
![image](https://github.com/user-attachments/assets/ada1dbae-916c-4dbb-8ce0-bb72a744ab28) 

- [[GitHub Link Profile]](https://github.com/ISIS-3510-Mobiles/Kotlin/blob/Auth/app/src/main/res/layout/activity_home.xml)

**Description of the view:**  The Profile View in EcoStyle offers users a centralized hub to view and update their personal information. It displays a profile picture, along with fields for name and email. all of which are neatly centered and easy to read, adhering to the app’s color palette for clarity and consistency. The inclusion of an "Update Info" button allows users to conveniently modify their profile details and navigate back to the registration form for further changes. This view is useful as it gives users control over their data in a visually clean interface, promoting engagement and trust while keeping the overall user experience smooth and intuitive.

---

## **3. List View**

### **Dart Team**
![image](https://github.com/user-attachments/assets/e22160ce-bf1c-4684-92d7-b140b3aa1ca8)

- **Description of the view:** 
The List of Items view showcases multiple product listings, all featuring the same "Uniandes hoodie" (just to preview the final product, it will include all the products offered in further micro-sprints).  The items are displayed in a grid format, with four identical product cards in a 2-columns layout. Each card contains a product image, the price ($120,000), and a short description ("Uniandes hoodie"). The design is clean and symmetrical, with a white background highlighting the items and a small heart icon under each card in order to add items to a favorites list. The consistent use of product cards offers a user-friendly browsing experience, allowing for quick scanning of available items. The search bar and navigation icons at the top facilitate easy product searching and cart access.

- [[Github Link List]](https://github.com/ISIS-3510-Mobiles/Flutter/tree/list-details)

### **Kotlin Team**
- **Upload Image:** 
 
![image](https://github.com/user-attachments/assets/767541d6-4018-46a9-bad7-6128cd95c64e)

- **Description of the view:**  
The List View serves as the primary shopping interface, showcasing multiple products in a neatly organized grid layout. Each product card features an image, the name "Item 1," and the price "$120,000," all clearly displayed for quick browsing. The grid format allows users to view multiple items simultaneously, promoting an efficient shopping experience. The heart icon next to each product suggests that users can easily favorite items for future reference. This view also includes a search bar at the top, designed with rounded corners for a modern look, and supports easy navigation with icons for accessing the menu and the shopping cart. The use of a clean, minimalistic design with a dark green (#012826) header provides a cohesive aesthetic that aligns with EcoStyle’s eco-conscious branding. This view is particularly useful for users who want to quickly scan through the product catalog and narrow down their choices using the search functionality.


- **[[GitHub Link]](https://github.com/ISIS-3510-Mobiles/Kotlin/blob/List/app/src/main/java/com/example/ecostyle/MainActivity.kt)**

---

## **4. Detail View**

### **Dart Team**
![image](https://github.com/user-attachments/assets/7d156ea7-947a-4d13-9a62-6734ee3249f1)

- **Description of the view:**  
The Detail View provides a focused look at a specific product, in this case, a "Uniandes hoodie." The page highlights the product image at the center with a clear price label, "$120,000", followed by a description of the item, including size information and personal notes from the seller. The user is presented with two distinct green buttons, one for buying the product and another for adding it to the shopping cart, making the purchasing process straightforward and accessible. It also includes a button to go to the previous page (List of Items view) and a search button (not yet implemented with a search operation, but added nonetheless as it is supposed to work eventually).

- [[Github Link Detail]](https://github.com/ISIS-3510-Mobiles/Flutter/tree/list-details)

### **Kotlin Team**
- **Upload Image:** 
 
![image](https://github.com/user-attachments/assets/a00d9473-1629-4b6c-88b7-2350a9dcc2a3)

- **Description of the view:**  
The Product Detail View offers a focused presentation of a single product, allowing users to explore it in greater detail. A large, high-quality product image dominates the upper section, making it easy for users to visualize the item they are interested in. The product name  is displayed prominently, followed by a bold price tag ensuring the key information is immediately visible. Below the price, a brief description of the product provides additional context, such as size and usage details, enhancing the user’s understanding of the item. The view includes two clear call-to-action buttons— "Comprar" (Buy) and "Agregar al Carrito" (Add to Cart)—to guide users toward the next steps in the purchasing process. The inclusion of a heart icon next to the price allows users to favorite the product for future reference. With its clean layout, this view is highly functional for users looking to make informed purchasing decisions. The consistent use of EcoStyle’s color palette, especially the dark green and lime green accents, helps maintain a cohesive user experience across different sections of the app.
- **[[GitHub Link]](https://github.com/ISIS-3510-Mobiles/Kotlin/blob/Detail/app/src/main/java/com/example/ecostyle/view/MainActivity.kt)**

---

## **5. Sustainability View**

### **Dart Team**
- **Upload Image:**  
![image](https://github.com/user-attachments/assets/1d920352-0fa2-4690-b3d8-4cc1ba0a85a8)

- **Description of the view:**  
Progress bars for each sustainability metric stipulated on the project description.
- [**[GitHub Link]**](https://github.com/ISIS-3510-Mobiles/Flutter/tree/sustainability/flutter_application_1/lib/features/personalization/screens/sustainability)

### **Kotlin Team**
- **Upload Image:**  
<img width="229" alt="Captura de pantalla 2024-09-21 a la(s) 3 44 19 a m" src="https://github.com/user-attachments/assets/66f3cfe6-8d2c-4925-89c8-b2ee7da2518b">

- **Description of the view:**  
- **Description of the view:**  
- **Header:** Features "EcoStyle" in white text on a dark green background, with a search bar and a shopping cart icon.
- **Circular Icon:** A large recycling symbol, representing sustainability and eco-friendly actions.
- **Environmental Data:** Displays three horizontal bars indicating:
  - **Water Saved:** Blue and grey bar.
  - **Waste Diverted from Landfill:** Yellow and grey bar.
  - **CO2 Emissions Prevented:** Green and grey bar.
- **CO2 Emissions Bar:** A larger bar at the bottom highlights "CO2 Emissions Prevented" as the main focus.

- [**[GitHub Link]**] (https://github.com/ISIS-3510-Mobiles/Kotlin/blob/checkout-view/app/src/main/res/layout/activity_sustainability.xml)

---

## **6. Payment View**

### **Dart Team**
- **Upload Image:**  
![image](https://github.com/user-attachments/assets/ef1b03ba-f86a-4331-ae13-f89f11b3cc3f)
![image](https://github.com/user-attachments/assets/47201dc9-1b5e-4efe-91f6-828e3c463958)

- **Description of the view:**  
Cart View:

The Cart View displays the list of items a user has added to their shopping cart. It typically includes:

- Cart Items: A detailed list of products with each item's name, price, and quantity.
- Buttons: Options to increase/decrease item quantities, remove items, or proceed to checkout.
- Subtotal: Shows the total price of the items before any taxes, shipping, or discounts.

This view allows users to review, modify, or remove items before proceeding to the payment process.
Checkout View:

The Checkout View finalizes the purchase and collects the necessary details for the order. It contains:

- List of Cart Items: A summary of all items in the cart.
- Subtotal, Shipping, and Total: A breakdown of the costs (subtotal, shipping, and final total).
- Payment Methods: Options for users to choose their preferred payment method (e.g., Credit Card, Cash on Delivery).
- Shipping Address: Displays the shipping details where the order will be delivered, with a placeholder address in this case.
- Checkout Button: Allows the user to finalize the order, triggering a success confirmation message or completion process.

Together, these views guide the user through the shopping experience, from reviewing their cart to completing their order.
- [**[GitHub Link]**](https://github.com/ISIS-3510-Mobiles/Flutter/tree/sustainability/flutter_application_1/lib/features/shop/screens)

### **Kotlin Team**
- **Upload Image:**  
![purchase](https://github.com/user-attachments/assets/42555080-2882-4e8e-a392-6a7ce7395ec2)

- **Description of the view:**  

- **Header:** Displays "EcoStyle" in white text against a dark green background. Next to the title is a search bar and a shopping cart icon.
- **Input Fields:** Includes three grey input fields for entering the user's name, address, and phone number.
- **Payment Methods:** Shows a section for payment methods, with "Nequi" listed as an option.
- **Product and Price:** Sections for entering product quantity and displaying the total price.
- **Complete Purchase Button:** A green button labeled "COMPLETE PURCHASE" for completing the transaction.

- [**[GitHub Link]**] (https://github.com/ISIS-3510-Mobiles/Kotlin/blob/checkout-view/app/src/main/res/layout/activity_checkout.xml)


