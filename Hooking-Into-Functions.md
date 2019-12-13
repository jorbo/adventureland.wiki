To create a custom handler for certain functions for example `on_cm` or `handle_command` we assign it like so:  
```js
on_cm = (from: string, data: any) => {
    game_log(from + " sent a cm");
};

handle_command = (command, args) => {
    if(command === "clear"){
        clearGameLog();
    }
};
```
*Note:* This removes the default implementation.