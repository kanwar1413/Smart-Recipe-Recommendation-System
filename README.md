# Group 26 : Smart Recipe Recommendation System

## Developers

| Name              | Role                 | Github     | Email                         |
| ----------------- | -------------------- | ---------- | ----------------------------- |
| Allen Clark       | Full Stack Developer | 1llen      | allenwangclark@gmail.com      |
| Kanwar Preet Kaur | Full Stack Developer | kanwar1413 | kanwarpreetkaur1413@gmail.com |
| Aldrin Fernandez  | Full Stack Developer | aldrin312  | aldrin_fernandez312@yahoo.com |
| Daniil Sen        | Full Stack Developer | Daniil-Sen | daniil.sen@gmail.com          |

## Project Description

This project develops a recipe recommendation system that combines computer vision, natural language processing, and generative AI to help users discover and create new recipes. The system allows users to identify ingredients through image recognition and receive both existing and AI-generated recipes based on their available ingredients. The project consists of three main components detailed below:

### Smart Ingredient Recognition

The system utilizes computer vision technology to identify ingredients through image uploads. Users can simply take a photo of their groceries or pantry items, and the system will automatically detect and catalog the ingredients. This feature streamlines the process of identifying available ingredients for recipe creation.

### Natural Language Processing

Allow the user to make any requests for dietary changes, preferences, or restrictions. The system then generates a recipe based on the user's inputs and retains that information for all future recipe recommendations.

### AI-Powered Recipe Engine

The system leverages generative AI to create unique recipes based on available ingredients and user preferences. Going beyond traditional recommendation systems, this engine can generate entirely new recipes, complete with instructions, cooking times, and nutritional information. The engine takes into account dietary restrictions, cooking skill level, and preparation time to create recipes that are both innovative and practical. Users can also receive recommendations from existing recipes in the database, providing a blend of tried-and-tested and AI-generated culinary options.

## Tech Stack

### Backend

- **Primary Framework**: Python FastAPI for high-performance API endpoints
- **Computer Vision Processing**:
  - OpenCV for image preprocessing and ingredient detection
  - TensorFlow/YOLO for object detection and classification
  - Custom ML models for quantity estimation
- **Recipe Engine**:
  - OpenAI API for recipe generation
  - scikit-learn for recommendation algorithms
  - pandas for data manipulation
  - NumPy for numerical computations

### Frontend

- **Framework**: React with Next.js for server-side rendering
- **UI Components**:
  - Material-UI (MUI) for core components
  - Tailwind CSS for custom styling
  - React Query for server state management
- **Image Processing**:
  - React Dropzone for image uploads
  - Canvas API for image preview and manipulation
- **Data Visualization**:
  - Chart.js for nutrition information visualization

### Database

- **Primary Database**: SQLite for structured data storage
- **Image Storage**: Azure Blob for ingredient images

### Development Tools

- **IDE**: Visual Studio Code with extensions:
  - Python extension
  - ESLint
  - Prettier
  - Docker
- **API Testing**:
  - Postman for API endpoint testing
- **Version Control**:
  - Git for source control
  - GitHub for repository hosting
  - GitHub Actions for CI/CD
- **Containerization**:
  - Docker for containerized development

## Infrastructure

- **Cloud Provider**: Microsoft Azure
  - App service used to host front-end, back-end, and microservice apps.
  - Key Vault used to securely store and retrive secrets and keys.
  - SQL Database for relational database hosting.
  - Blob Storage for file storage.
  - Other services that will handle networking, security, resource management, etc.
- **CI/CD**: GitHub Actions for automated testing and deployment

## External Repositories

### Frontend repository

- [GitHub Repository](https://github.com/1llen/g26_capstone-front-end.git)

The deployed front-end can be found [here](https://g26-capstone-front-end-dcdfabdfhkakegcq.canadacentral-01.azurewebsites.net/).

### Authentication repository

- [GitHub Repository](https://github.com/kanwar1413/g26-capstone-auth)

The deployed authentication endpoint can be found [here](https://g26-capstone-auth-g6aegkcrdxceduck.canadacentral-01.azurewebsites.net/), with the "/" endpoint resulting in a health check.

### Backend AI repository

- [GitHub Repository](https://github.com/aldrin312/g26_capstone-back-end)

The deployed back-end endpoint can be found [here](https://g26-capstone-back-end-dtb6a5fhfxbje7ew.canadacentral-01.azurewebsites.net/), with the "/" endpoint resulting in a health check.

## Implementation Phases

### Phase 1: Core Infrastructure and Basic Recipe Management

- Set up development environment and project structure
- Implement basic database schema for recipes and ingredients
- Create basic REST API endpoints for recipe CRUD operations
- Develop initial frontend with basic UI components
- Implement user interface for manual recipe input and viewing
- Set up Azure public cloud infrastructure and deployment pipeline

**Deliverables:**

- Working development environment
- Basic database for recipes and ingredients
- REST API endpoints for recipe management
- Simple web interface for viewing recipes
- CI/CD pipeline

### Phase 2: Computer Vision and Ingredient Recognition

- Implement image upload functionality
- Develop image preprocessing pipeline
- Train/implement ingredient recognition model
- Create API endpoints for image processing
- Develop UI for ingredient display and management

#### Deliverables

- Working image upload system
- Ingredient recognition functionality
- Updated UI with image processing features

### Phase 3: Natural Language Processing and User Preferences

- Implement user preference data model
- Create NLP pipeline for processing user preferences
- Develop preference management API endpoints
- Create UI for inputting and managing preferences (user profile)
- Implement preference-based filtering system

**Deliverables:**

- User preference system
- Natural language processing for dietary requirements
- Updated UI with preference management
- Basic filtering functionality

### Phase 4: AI Recipe Generation and Advanced Features

- Integrate OpenAI API for recipe generation
- Implement recipe generation logic
- Create recipe modification system

**Deliverables:**

- AI recipe generation system
- Recipe modification functionality

### Phase 5: Testing, Optimization, and Polish

- Comprehensive system testing
- Performance optimization
- UI/UX improvements
- Bug fixes and refinements
- Documentation completion

**Deliverables:**

- Fully tested system
- Optimized performance
- Polished user interface
- Complete documentation
- Production-ready deployment
