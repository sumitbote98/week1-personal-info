# ----------------------------------------
# Personal Information Manager
# Name: Your Name
# Description: This program stores and displays personal information
# ----------------------------------------

# Display welcome message
print("=" * 40)
print("    PERSONAL INFORMATION MANAGER")
print("=" * 40)
print()

# ----------------------------------------
# Step 1: Store static information
# ----------------------------------------

# These variables store basic personal details
name = "Sumit Sanjay Bote"      # Stores name (string)
age = 20                # Stores age (integer)
city = "Kolhapur"           # Stores city (string)
hobby = "Playing Cricket"       # Stores hobby (string)

# ----------------------------------------
# Step 2: Get user input
# ----------------------------------------

print("Please tell me about yourself:")
print("-" * 30)

# Ask user for favorite food
favorite_food = input("What's your favorite food? ").strip()

# Validate input (should not be empty)
while favorite_food == "":
    print("Please enter a valid food!")
    favorite_food = input("What's your favorite food? ").strip()

# Ask user for favorite color
favorite_color = input("What's your favorite color? ").strip()

# Validate input (should not be empty)
while favorite_color == "":
    print("Please enter a valid color!")
    favorite_color = input("What's your favorite color? ").strip()

# ----------------------------------------
# Step 3: Process data
# ----------------------------------------

# Calculate age in months
age_in_months = age * 12

# Format user input (capitalize first letter)
favorite_food = favorite_food.capitalize()
favorite_color = favorite_color.capitalize()

# ----------------------------------------
# Step 4: Display information
# ----------------------------------------

print()  # Blank line for spacing
print("=" * 40)
print("        YOUR INFORMATION")
print("=" * 40)
print()

# Display stored information using f-strings
print(f"Name: {name}")
print(f"Age: {age} years ({age_in_months} months old)")
print(f"City: {city}")
print(f"Hobby: {hobby}")
print()

# Display user input information
print(f"Favorite Food: {favorite_food}")
print(f"Favorite Color: {favorite_color}")
print()

# ----------------------------------------
# Step 5: Goodbye message
# ----------------------------------------

print("=" * 40)
print("Thank you for using the program!")
print("=" * 40)