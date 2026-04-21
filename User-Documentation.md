## Overview  

The Meal Planning & Nutrition Tracking Application helps users:

- Plan daily and weekly meals  
- Track calories and macronutrients
- Store and manage recipes  
- Build meal plans  
- Keep up with fitness and nutrition goals  

All data is stored locally using `.txt` files.

---

## Getting Started  

### 1. Launching the Application  

In terminal:
- Set the working directory to MealPlannerApp `cd MealPlannerApp`
- Run the program using `dotnet run` 

Downloaded from zip:
- Run the programming using `dotnet .\MealPlannerApp.dll`
---

## User Setup  

On first run, you will be prompted to enter:

- Name  
- Nutrition Goals  

This information is saved in the `userProfile.txt` file for tracking functions and can be changed at any time.

---

## Data Storage  


| File Name     | Purpose                          |
|--------------|----------------------------------|
| `userProfile.txt`    | Stores user name and goals       |
| `recipes.txt` | Stores all recipes               |
| `weeklyMealPlan.txt`| Stores weekly meal plan          |

---

## Main Menu Options  

<img width="249" height="566" alt="menu03" src="https://github.com/user-attachments/assets/edff311b-c109-4547-8840-ac82a72ac3c4" />


### 1. View User Marco Goals

View goals set by the user 

---

### 2. Add Daily Food Entry

Add and confirm meals  

---

### 3. View Daily Macro Summary

Breakdown of the current day nutrients 

---

Displays all saved recipes with:

- Name  
- Category  
- Calories  
- Protein, Carbs, Fat  

---

### 4. View Recipes  



Displays all saved recipes with:

- Name  
- Category  
- Calories  
- Protein, Carbs, Fat  

---

### 5. Add New Recipe  

Allows you to create a new recipe.

You will be asked to enter:

- Recipe Name  
- Category  
- Calories  
- Protein  
- Carbs  
- Fat  

The recipe is saved automatically to `recipes.txt`.

---

### 6. Edit Recipe  

Modify an existing recipe:

- Select recipe by number  
- Edit any information in the recipe  

---

### 7. Delete Recipe  

Remove a recipe from the storage:

- Select recipe by number  

---

### 8. Create Weekly Meal Plan  

Plan meals for the week:

- Assign 3 meals per day  
- Choose from saved recipes   

Saved in `weeklyMealPlan.txt`.


---

### 9. Edit Weekly Meal Plan  

Update your plan:

- Select a day  
- Modify meals  
- Replace recipes 

---

### 10. View Weekly Meal Plan  

Displays your full weekly plan


---

### 11. Generate Grocery List  

Makes a grocery list based on what is being used from in the meal plan

---

### 12. Update Profile  

Change the user information 

---

### 13. Set Current Day 



---

### 14. View Current Day Meal Plan 



---

### 15. Exit Application  

Closes the program.