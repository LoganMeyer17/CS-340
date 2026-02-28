How do you write programs that are maintainable, readable, and adaptable? Especially consider your work on the CRUD Python module from Project One, which you used to connect the dashboard widgets to the database in Project Two. What were the advantages of working in this way? How else could you use this CRUD Python module in the future?

    Writing maintainable and readable code means keeping things organized and separating different parts of the program. In this project, I reused the CRUD Python module from Project One to handle all database connections and queries. Instead of mixing database code directly into the dashboard, the CRUD module handled the data while the dashboard focused on displaying it. This made the project easier to understand and update. If I needed to change how the database worked, I could update the CRUD module without changing the rest of the dashboard.

    This approach also makes the code more adaptable. The same CRUD module could be reused in other projects that need to connect to a MongoDB database. Keeping the database logic separate from the user interface makes future changes easier and keeps the program structured and clean.

How do you approach a problem as a computer scientist? Consider how you approached the database or dashboard requirements that Grazioso Salvare requested. How did your approach to this project differ from previous assignments in other courses? What techniques or strategies would you use in the future to create databases to meet other client requests?

    For this project, I started by reviewing the client’s requirements and understanding what the dashboard needed to do. I broke the project into smaller steps, such as connecting to the database, building the data table, writing the rescue category queries, and connecting everything using Dash callbacks. Working step by step helped me test each part before combining them into the final dashboard.

    This project felt different from earlier assignments because it required connecting multiple components together instead of just writing one function or solving one problem. In the future, I would continue breaking projects into smaller parts and building them piece by piece to make sure everything works correctly.



What do computer scientists do, and why does it matter? How would your work on this type of project help a company, like Grazioso Salvare, to do their work better?

    Computer scientists build systems that help organizations use data more effectively. In this project, the dashboard allows Grazioso Salvare to quickly filter and review dogs that match specific rescue categories. Instead of manually searching through records, they can use interactive tools to find the information they need faster.

    This kind of work matters because it improves efficiency and helps organizations make better decisions. By building clear and reliable systems, computer scientists help companies focus on their goals instead of struggling with data management.
