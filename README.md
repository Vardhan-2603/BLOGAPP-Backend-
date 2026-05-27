Hey there. This is the backend server for a personal finance tracker designed to help you stay on top of your income, expenses, and monthly budgets. It lets users sign up, log in securely, and keep tabs on where their money is going. Under the hood, the backend is built using Node js, Express js, and MongoDB with Mongoose.

When it comes to security, the API handles registration, login, and logout by encrypting passwords and using secure JSON Web Tokens. Once you are logged in, you can easily log your income or expenses under different categories. The system also calculates summaries for you, so you can see your total balance, filter by category, find your biggest expense, or get monthly statistics.

You can also set monthly and yearly budgets. The app compares your spending against the budget limit you set and lets you know if you are overspending. The codebase is kept clean and organized into separate folders for routing, database models, verification middleware, and authentication services.

To run the code locally, just install the dependencies and set up a configuration file with your database connection URL, port number, and token key. Once the server is running, you can test all the endpoints using the provided test HTTP request file.
