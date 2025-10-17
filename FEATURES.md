# AI Meal Planner - Features Documentation

## 🍴 Project Overview
The AI Meal Planner is an intelligent web application that generates personalized meal plans based on user's caloric needs, food preferences, and dietary restrictions. It combines algorithmic optimization with AI-powered meal descriptions to create a comprehensive meal planning experience.

## 🚀 Core Features

### 1. **User Profile Management**
- **Personal Information Input**
  - Name, age, gender selection
  - Weight and height input with dual unit support
  - Automatic BMR (Basal Metabolic Rate) calculation
  - Real-time calorie requirement display

- **Unit System Support**
  - Metric system (kg, cm)
  - Imperial system (lb, ft + in)
  - Automatic conversion between units

### 2. **Advanced Meal Planning Algorithm**
- **Knapsack Algorithm Implementation**
  - Optimal food selection to meet calorie targets
  - Dynamic programming approach for maximum efficiency
  - Considers all possible food combinations
  - Maximizes calorie intake while staying under target limits

- **Meal Distribution**
  - Breakfast: 50% of daily calories
  - Lunch: 33% of daily calories  
  - Dinner: 17% of daily calories
  - Automatic calorie allocation based on BMR

### 3. **Comprehensive Food Database**
- **Breakfast Items** (7 categories, 30+ items)
  - Protein sources (eggs, Greek yogurt, cottage cheese, turkey, salmon)
  - Whole grains (bread, oatmeal, quinoa, cereal, granola)
  - Fruits (berries, bananas, apples, oranges, grapefruit, melon)
  - Vegetables (spinach, tomatoes, avocado, bell peppers, mushrooms)
  - Healthy fats (nut butter, nuts, chia seeds, flaxseeds)
  - Dairy products (milk, cheese, yogurt, dairy-free alternatives)
  - Other items (honey, maple syrup, coffee, jam, peanut butter, cocoa)

- **Lunch Items** (7 categories, 40+ items)
  - Protein sources (grilled chicken, salmon, tofu, lean beef, shrimp)
  - Whole grains (brown rice, quinoa, pasta, barley, couscous)
  - Vegetables (leafy greens, broccoli, cauliflower, carrots, peppers)
  - Legumes (chickpeas, lentils, black beans, kidney beans, edamame)
  - Healthy fats (avocado, nuts, seeds, olive oil, coconut oil)
  - Dairy alternatives (Greek yogurt, cottage cheese, cheese)
  - Condiments and toppings (hummus, salsa, dressings, herbs)

- **Dinner Items** (7 categories, 50+ items)
  - Proteins (chicken breast, salmon, beef steak, tofu, shrimp, lentils)
  - Grains and starches (brown rice, quinoa, sweet potatoes, pasta)
  - Vegetables (broccoli, cauliflower, green beans, asparagus, Brussels sprouts)
  - Legumes (black beans, chickpeas, kidney beans, lentils)
  - Healthy fats (avocado, olive oil, nuts, seeds)
  - Dairy alternatives (Greek yogurt, cheese, almond milk)
  - Sauces and spices (tomato sauce, soy sauce, balsamic vinegar, herbs)

### 4. **AI-Powered Meal Descriptions**
- **Llama-3 70B Integration**
  - Powered by Groq API for fast AI responses
  - Creative meal naming and descriptions
  - Nutritional insights and meal explanations
  - Personalized meal recommendations

- **Smart Prompting System**
  - Context-aware prompts for each meal type
  - Example responses to guide AI creativity
  - Structured output format (100-150 words)
  - Focus on meal names, ingredients, descriptions, and nutrition

### 5. **Interactive Web Interface**
- **Streamlit-Based UI**
  - Modern, responsive web interface
  - Dark theme with custom styling
  - Real-time form validation
  - Interactive data tables and displays

- **User Experience Features**
  - Step-by-step meal planning process
  - Visual calorie breakdown by meal
  - Food item selection with preferences
  - Allergy and dietary restriction support
  - Chat-style AI responses

### 6. **Data Visualization & Analytics**
- **Meal Planning Dashboard**
  - Three-column layout for breakfast, lunch, and dinner
  - Calorie targets vs. actual calories consumed
  - Food item lists with nutritional data
  - Total calorie calculations per meal

- **Real-time Updates**
  - Dynamic calorie calculations
  - Instant meal plan generation
  - Live AI response streaming
  - Progress tracking throughout the session

### 7. **Algorithm Optimization Features**
- **Multiple Algorithm Support**
  - Knapsack algorithm (primary)
  - Random greedy algorithm (alternative)
  - Dynamic programming optimization
  - Performance comparison capabilities

- **Efficient Food Selection**
  - Optimal calorie utilization
  - Balanced macronutrient distribution
  - Variety in food choices
  - Preference-based filtering

### 8. **Configuration & Customization**
- **Theme Customization**
  - Dark theme with custom colors
  - Branded footer with team credits
  - Responsive design elements
  - Professional styling

- **API Configuration**
  - Secure API key management
  - Environment-based configuration
  - SSL verification options
  - Error handling and fallbacks

### 9. **Technical Features**
- **Backend Architecture**
  - Python-based application
  - Pandas for data manipulation
  - Requests for API communication
  - Streamlit for web framework

- **Data Management**
  - Structured food databases
  - Calorie tracking system
  - User session management
  - State persistence

### 10. **Security & Privacy**
- **API Security**
  - Secure API key storage in secrets.toml
  - HTTPS communication with Groq API
  - No data persistence of user information
  - Session-based data handling

## 🎯 Key Benefits

1. **Personalized Nutrition**: Tailored meal plans based on individual caloric needs
2. **Algorithmic Optimization**: Uses advanced algorithms for optimal food selection
3. **AI Enhancement**: Creative meal descriptions powered by state-of-the-art AI
4. **User-Friendly Interface**: Intuitive web interface with real-time feedback
5. **Comprehensive Database**: Extensive food database with accurate nutritional data
6. **Flexible Configuration**: Support for different units, preferences, and dietary needs
7. **Professional Quality**: Production-ready application with modern UI/UX

## 🔧 Technical Stack

- **Frontend**: Streamlit
- **Backend**: Python
- **Data Processing**: Pandas
- **AI Integration**: Groq API (Llama-3 70B)
- **Algorithms**: Knapsack, Dynamic Programming
- **Data Storage**: In-memory data structures
- **Configuration**: TOML files

## 📱 Usage Flow

1. **User Input**: Enter personal information and preferences
2. **BMR Calculation**: Automatic calculation of daily calorie needs
3. **Meal Planning**: Algorithm generates optimal food combinations
4. **AI Enhancement**: AI creates creative meal names and descriptions
5. **Results Display**: Comprehensive meal plan with nutritional breakdown
6. **Interactive Experience**: Chat-style AI responses for each meal

This AI Meal Planner represents a perfect blend of algorithmic optimization, AI creativity, and user experience design, making personalized meal planning both efficient and enjoyable.
