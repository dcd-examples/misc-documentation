# VS Code and SQLite Extension Fix

If you experience an error trying to open a database file in VS Code using the SQLite extension by alexcvzz, here is the fix.

1. Navigate to the _.vscode_ folder in your Home directory, open the following file: `extensions\alexcvzz.vscode-sqlite-0.14.1\dist\extension.js`
2. At line 1 column 29338, replace:
   
   `type=\"table"\ OR type=\"view\"` 
   
   with
   
   `type='table' OR type='view'`