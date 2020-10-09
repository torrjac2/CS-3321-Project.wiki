Below is a class diagram showcasing the basic layout of the system to be built. This does not 100% represent the final product.  

![System Class Diagram](https://lucid.app/publicSegments/view/156b320f-0521-44e9-8005-087f894fdea5/image.png)

Design Patterns:

The design of this system is primarily focused on the user experience, leading to a rather customization platform for the user to create and manage events how they prefer. The system relies on two main design patterns: composite design and observer design. The composite nature of the system lies with the structure of the userbase, alongside the adminastrative and employee classes. This structure will keep the necessary checks and balances to hold capabilities to the right user in the system. The observer design comes into use with the calendar and alert systems, where the user can observe any changes made to the system and the system can notify the user of those changes. These two design elements can better keep an efficient workflow for the end user.   