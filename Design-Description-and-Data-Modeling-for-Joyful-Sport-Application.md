![1](https://github.com/2911688779/XJCO2912-XJCO2913/assets/127006031/94d846f1-8503-48a1-a678-c309a6c2e90c)

System Architecture Overview
Joyful Sport is structured into three main layers to ensure modularity, scalability, and maintainability:

Front-end Layer: Utilizes React for dynamic rendering and user interaction, creating an engaging user interface. This layer is responsible for presenting the user interface and handling user interactions.
Back-end Layer: Developed with Java using Spring Boot to build RESTful APIs that process requests and interact with the database.
Database Layer: Uses PostgreSQL, offering robust data storage and retrieval capabilities, ensuring data integrity and support for complex queries.
Key Components
Motion Trajectory Tracking: Integrates GPS technology to capture and display the user’s movement in real-time on a map interface.
Social Interaction: Modeled after social media platforms like WeChat Moments, it allows users to share posts, comment, and interact with other users.
Event Participation: Supports activities with varying access levels for paid and free users, enabling event creation and participation.
Membership Benefits: Manages user subscriptions and benefits, such as discounts and exclusive content.
Data Model
Entities and Relationships:

User: Stores user information and authentication data.
Attributes: User ID, Username, Password, Email, Subscription Type.
Relationships: Posts many ‘Activities’, can have many ‘Interactions’.
Activity: Represents an event or an exercise session.
Attributes: Activity ID, Name, Type (Run, Cycle, Drive), Duration, Route, Creator ID.
Relationships: Created by one ‘User’, joined by many ‘Users’.
Post: Facilitates social interactions among users.
Attributes: Post ID, Content, User ID, Timestamp.
Relationships: Belongs to one ‘User’, can have many ‘Comments’.
Comment: Represents user comments on posts.
Attributes: Comment ID, Content, Post ID, User ID, Timestamp.
Relationships: Belongs to one ‘Post’, made by one ‘User’.

Technology Selection
Front-end: React for UI, Redux for state management, and React Router for navigation.
Back-end: Java with Spring Boot for API development and Maven for project management.
Database: PostgreSQL, chosen for its cross-platform capabilities and robustness.
Map Integration: Initially attempted with Gaode Map but switched to Mapbox for better performance and flexibility.
Summary
This architecture and data model provide a comprehensive framework for the Joyful Sport application, supporting its functionality and ensuring user engagement through interactive and dynamic features. The structured approach in system development and the choice of technology have been crucial in addressing both the immediate and evolving needs of the user base.