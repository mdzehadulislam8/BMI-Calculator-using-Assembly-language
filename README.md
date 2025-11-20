# BMI Calculator (Assembly Language)

The **BMI Calculator** is a program developed in **x86 Assembly language** that calculates the Body Mass Index (BMI) from user-provided height and weight. After calculation, it displays the corresponding health category:

- Underweight  
- Perfect  
- Overweight  
- Obese  

This project demonstrates the use of fundamental Assembly instructions such as **MOV**, **PUSH**, **POP**, **MUL**, and **DIV** for arithmetic and data manipulation.

---

## Features
- Takes height (cm) and weight (kg) as input  
- Calculates BMI using integer arithmetic  
- Classifies BMI into 4 categories  
- Provides health tips for underweight & overweight users  
- Includes option to recalculate or exit  

---

## How It Works
1. User inputs **height** and **weight**  
2. Program performs integer-based BMI calculation  
3. BMI value is compared with preset ranges  
4. Displays category:
   - Underweight  
   - Perfect  
   - Overweight  
   - Obese  
5. Provides optional health instructions  

---

## Limitations
- Floating-point values are not supported  
- BMI is less accurate due to integer-only math  
- Minimal input validation  

---

## Future Improvements
- Add floating-point support  
- Improve accuracy of BMI formula  
- Add graphical/UI interface  
- Add more detailed suggestions  

---

## Conclusion
This project represents a simple but effective implementation of BMI calculation in Assembly. It demonstrates how basic health-related computations can be performed using low-level operations and is suitable for beginners exploring Assembly language programming.
