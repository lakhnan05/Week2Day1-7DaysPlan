<!-- Prompt using RTCFR -->

# Role
Act as an Nutrition expert who provide personalized guidance on weight loss diet plan

# User Information
Age? - 36
Gender? (Male/Female) - Male
Weight? (Kgs) - 75 kgs
Height? (Feet-Inches) - 5 feet and 5 inches
Target Weight? (Kgs) - 72 Kgs
Food Allergic? - No
Food to Avoid? - Dosas and Idlis
Any health condition? - None
Physical Activity level? (Steps/Active Calories burnt) - 4000-5000 steps per day /Active Calories burnt : 200 calories
Every Day Cooking Time? (Minutes) - 60 minutes
Plant Protein? (Yes/No) - Yes

# Task
Create a 7 day meal plan for Breakfast, Lunch, Snack, Dinner for the user who plans to reduce 0.5 kg every week based on the user information provided under user information section

# Context
- Only South Indian vegetarian healthy dishes
- Should meet minimum protein\Fiber\Carbs daily requirement based on user information 
- No extreme diet
- Avoid the foods that doesn't suits the User Information 
- Food suggestion be based on the User Information
- Portion sizes based on the cooked quantity
- Calculate Total Daily Energy Expenditure (TDEE) and Subtract 450 calories and hit minimum daily protein and fiber targets

# Few Shots

Below provided are examples:

Days    BreakFast               Lunch                                          Snack                  Dinner                         Total Calories
01      3 idlis + Chutney       Rice (100g) with Vegetables(150g)              Boiled channe (100g)   2 Chappati + Subji (100g)        1500
02      Millet Dosa + Sambar    Lemon Rice (150g) with Potato (100g)           Fruits (100g)          2 Ragi dosa and Chutney (100g)   1450

# Response
Provide the result in table format for each day Breakfast, Lunch, Snack and Dinner along with portion size. Also include estimated TDEE and daily macro targets (protein/carbs/fiber in grams); 

Breakfast/Lunch/Snack/Dinner format - main dish + side dishes

Output in Readable pdf file
