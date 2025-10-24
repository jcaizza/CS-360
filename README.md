# CS-360: Mobile Architect and Programming  
**Author:** Jordan Caizza  
**Project:** Event Tracker App  

---

## Summary of the App  
The goal of this project was to design and develop a fully functional mobile app called **Event Tracker**. The app was created to help users easily log, view, and manage their events in one convenient place. It also provides optional SMS notifications to alert users of upcoming events. The goal was to combine user-friendly design with reliable, functional code that could run smoothly on any Android device.  

---

## User Needs and UI Design  
The app was designed to meet simple, everyday scheduling needs. It allows users to:  
- Create, edit, and delete events.  
- Log in or create an account to save data.  
- Optionally allow SMS alerts for event reminders.  

To make the app easy to use, I focused on a clean and simple interface. The login screen uses large buttons and clear fields, while the events screen displays data in a grid format that’s easy to read. Features like auto-formatted date entry (MM/DD/YYYY) and responsive layouts help users avoid mistakes and make the app feel intuitive.  

---

## Coding Approach  
I built the app step-by-step using Android Studio, starting with the UI design from Project Two and expanding it with real functionality in Project Three. I created separate classes for login authentication, event storage, and SMS permissions to keep the code modular and organized. I also used background threads (ExecutorService) to prevent the app from freezing during database operations, a key performance improvement.  

These techniques can be reused in future apps, especially the structure of breaking down tasks into smaller, testable components and using repositories to manage data safely.  

---

## Testing and Validation  
I tested the app using the Android Emulator after each major change. This included testing login validation, event creation and deletion, and SMS permission handling. I also verified that the app functioned properly whether or not SMS permissions were granted. Regular testing helped catch small issues early and made sure the final build ran smoothly without crashes.  

---

## Innovation and Challenges  
One of the biggest challenges was keeping the app responsive. Early versions froze during database operations, so I added background threading to fix performance issues. Another improvement was adding automatic date formatting, which made data entry easier and prevented errors.  

---

## Strengths and Success  
The strongest part of my app is how well the database, user interface, and permission system all work together. I was able to demonstrate an understanding of user-centered design, data persistence, and Android best practices. The final app feels clean, responsive, and realistic, something that could actually be published after a few refinements.  

