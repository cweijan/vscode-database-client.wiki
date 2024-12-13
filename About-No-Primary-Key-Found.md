When the extension does not recognize a table's primary key, the changes you make may affect more records than expected(The performance is that the column type cannot be displayed).

![2](https://github.com/cweijan/vscode-database-client/assets/27798227/0fd5ec61-bf6c-4360-a8bf-9ca44c22d799)


This is usually because no schema was selected when binding the connection, therefore, please select the corresponding schema when you bind the connection.
![image](https://github.com/cweijan/vscode-database-client/assets/27798227/1ecd59a3-2f96-4062-8e37-70110a5f13ba)


If your table has a primary key and the above operation does not work, this might be a bug. Please report it on the [issue tracker](https://github.com/cweijan/vscode-database-client/issues/new/choose).