const readline = require('readline');

const rl = readline.createInterface({
    input: process.stdin,
    output: process.stdout
});

rl.question("Enter first number: ", (num1) => {
    rl.question("Enter second number: ", (num2) => {
        rl.question("Enter operator (+, -, *, /): ", (operator) => {

            num1 = Number(num1);
            num2 = Number(num2);

            function calculator(num1, num2, operator) {
                if (operator === "+") {
                    return num1 + num2;
                } else if (operator === "-") {
                    return num1 - num2;
                } else if (operator === "*") {
                    return num1 * num2;
                } else if (operator === "/") {
                    return num1 / num2;
                } else {
                    return "Invalid Operator";
                }
            }

            console.log("Result:", calculator(num1, num2, operator));
            rl.close();
        });
    });
});