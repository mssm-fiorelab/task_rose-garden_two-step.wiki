# Rose Garden Game (Two-Stage - Intrinsic Reward Version)

This guide explains how the game code works and how to make code modifications.

## Getting Started

The game can be accessed at: [Rose Garden Two-Step](https://rose-garden-two-step.vercel.app/)

To get started with the task_rose-garden_two-step project, follow these steps:

1. Clone the repository to your local machine:
   ```bash
   git clone https://github.com/emberlzhang/task_rose-garden_two-step.git
   ```

2. Navigate into the project directory:
   ```bash
   cd /YOUR_FOLDER_PATH_HERE/task_rose-garden_two-step
   ```

   **Note**: The folder path depends on where you downloaded the folder. For example:
   ```bash
   cd /Documents/Sinai_Projects/Code/task_rose-garden_two-step
   ```

## Project Structure

### Main Files and Folders

* **src/App.js**: Contains all the main game logic. Most gameplay modifications (stages, probabilities, game flow) happen here.
* **index.html**: Provides the project structure, including React component loading and external resource linking.
* **App.css**: Handles all styling aspects (fonts, colors, spacing, alignment).
* **/public/img**: Contains all game images (gardeners, stores, roses).

### Key Variables

* **stage**: Controls current game stage ('instructions', 'stage1', 'stage2')
* **garden**: Array holding garden state (position and color of each rose)
* **roseCount**: Tracks number of roses in the garden
* **selectedStore**: Tracks player's Stage 1 store selection
* **currentGardenerPair**: Stores Stage 2 gardener image paths based on store selection

### Key Components

* **showInstructions()**: Displays initial game instructions and start button
* **showStage1()**: Handles store selection interface
* **showStage2()**: Manages gardener selection and rose distribution
* **showGarden()**: Renders the growing rose garden using canvas

### Key Functions

* **chooseStore(store)**: Processes store selection and determines Stage 2 gardener pairs
* **chooseGardener(gardener)**: Handles gardener selection and rose color assignment
* **addRoseToGarden(roseColor)**: Places roses in valid garden positions
* **drawRose(ctx, rose)**: Handles rose rendering with proper clipping and positioning

## Making Modifications

Here are common modification scenarios:

### Adding New Stages

1. Define new `showStageX()` functions
2. Update stage state variable
3. Implement stage transitions

### Modifying Probabilities

Adjust `chooseGardenerPair()` randomValue conditions to change gardener pair frequencies.

### Customizing Roses

1. Update `chooseGardener()` with new random outcomes
2. Add new rose images to `/public/img`
3. Modify `drawRose()` to handle new colors

## Version Control

### Publishing Changes

1. Stage your changes:
   ```bash
   git add .
   ```

2. Commit with a description:
   ```bash
   git commit -m "Your descriptive commit message here"
   ```

3. Push to remote:
   ```bash
   git push origin main
   ```

### Handling Merge Conflicts

1. Pull latest changes:
   ```bash
   git pull origin main
   ```

2. Resolve conflicts in marked files

3. Stage resolved files:
   ```bash
   git add <resolved-file>
   ```

4. Commit resolution:
   ```bash
   git commit -m "Resolved merge conflict in <filename>"
   ```

5. Push resolved changes:
   ```bash
   git push origin main
   ```

**Tip**: Consider using [Github Desktop](https://desktop.github.com/download/) for easier conflict resolution.

## Local Development

1. Install dependencies:
   ```bash
   npm install
   ```

2. Start local server:
   ```bash
   npm start
   ```

3. Visit `http://localhost:3000` in your browser

## Deployment

The project is deployed using Vercel, a platform specialized for frontend deployments.