# Rose Garden Game (Two-Stage - Intrinsic Reward Version)

This guide explains how the game code works and how to make code modifications. 

Link to Codebase: https://github.com/Center-for-Computational-Psychiatry/task_rose-garden_two-step

Link to Task: https://rose-garden-two-step.vercel.app/

Getting Started
To get started with the task_rose-garden_two-step project, you need to clone the repository from GitHub to your local machine. 
Open your terminal and run the following command to clone the repository:
git clone https://github.com/emberlzhang/task_rose-garden_two-step.git

Once the cloning process is complete, navigate into the project directory:
cd /{YOUR_FOLDER_PATH_HERE/task_rose-garden_two-step
Tip: The folder path depends on where you downloaded the folder. An example of an appropriate cd command with folder path might be:
cd /Documents/Sinai_Projects/Code/task_rose-garden_two-step

## How the Game Code Works
### Main Files and Folders
src/App.js: This file contains all the main game logic for the Rose Garden Game. Most changes to the gameplay, such as altering the number of stages, modifying probabilities, or changing the flow of the game, will happen here.
index.html: This file provides the structure of the project. It includes the basic HTML skeleton, such as loading the React (React.JS is the Javascript framework used for this particular project) components and linking to the external CSS files and images.
App.css: This file is responsible for styling the game. It handles visual aspects such as fonts, colors, spacing, and alignment of the images and elements on the page. If you need to adjust the appearance of the game, you should modify this file.
/public/img: This folder contains all the images used in the game, including images of the gardeners, gardening stores, and roses. If you need to update or replace images, you should do it here.

### Key Variables
stage: Controls the current stage of the game ('instructions', 'stage1', or 'stage2'). Use this variable to manage the flow of the game and switch between different stages.
garden: An array that holds the state of the garden, including the position and color of each rose. This array is updated whenever a new rose is added.
roseCount: Tracks the number of roses currently in the garden. This value increments each time a new rose is added.
selectedStore: Tracks which gardening store the player selects in Stage 1. This variable helps determine which pair of gardeners the player will be presented with in Stage 2.
currentGardenerPair: Stores the two gardener image paths to display in Stage 2, based on the store selection and probability rules.

### Key Components
showInstructions(): This component displays the instructions for the game at the start. It explains the gameplay and contains a button that begins the game, transitioning to Stage 1.
showStage1(): This component displays the first stage of the game, where the player selects between two gardening stores. Clicking on one of the stores will set the store choice and transition to Stage 2.
showStage2(): This component handles the second stage of the game, where the player chooses a gardener to talk to. The gardener images are displayed, and clicking one results in receiving either a red or yellow rose, which is added to the garden.
showGarden(): This component renders the rose garden as it grows with each rose added. It uses a <canvas> element to display the roses in the garden.

### Key Functions
chooseStore(store): This function is called when the player selects a gardening store. It sets the selected store and triggers the next stage. It also determines which pair of gardeners will be shown in Stage 2.
chooseGardener(gardener): This function is called when the player selects a gardener. It randomly assigns either a red or yellow rose and adds it to the garden. After this, the game returns to Stage 1 for the next round.
addRoseToGarden(roseColor): This function handles the logic of adding a rose to the garden. It selects a random location within the garden grid and places the rose at that position, ensuring that the location matches the correct type of flower bed and is not already occupied by another rose.
drawRose(ctx, rose): This function handles the drawing of each rose on the canvas. It uses image files to represent red and yellow roses and ensures they are drawn in circular clipping paths to appear round instead of square.
How to Modify the Game
Below are examples of common things you might want to change in the codebase. If you get stuck, copy the experiment.ts file into ChatGPT and your desired change for suggestions.
Adding New Stages: To add more stages to the game, define additional showStageX() functions similar to showStage1() and showStage2(), and update the stage state variable to manage the transitions between stages.


Modifying Probability: The probability of receiving a particular gardener pair in chooseGardenerPair() can be adjusted by changing the randomValue conditions. For example, altering the values will increase or decrease the likelihood of encountering specific pairs.


Customizing Roses: If you'd like to introduce more rose colors, update the chooseGardener() function to include additional random outcomes, and add corresponding rose images to the /public/img folder. Update drawRose() to handle the new colors.

## Using Git for Version Control

Publishing (“Pushing”) Changes:
After making changes to the code, add your changes to be committed:
git add .

Commit your changes with a descriptive message:
git commit -m "Your descriptive commit message here"

Push your changes to the remote repository:
git push origin main

Handling Merge Conflicts:
If there are merge conflicts when pulling the latest changes from the repository, first pull the changes:
git pull origin main

Resolve any conflicts that arise. Git will mark the conflicting sections in the affected files. Edit these files to resolve conflicts, then add and commit the resolved files:
git add <resolved-file>
git commit -m "Resolved merge conflict in <filename>"

Tip: If merging conflicts arise and are difficult to solve through the terminal, consider downloading [Github Desktop](https://desktop.github.com/download/) for an easier time. 

Finally, push the resolved changes back to the repository:
git push origin main

### Running a Local Server for Development
To test the application locally, you need to run a local server. Here’s how:
Ensure you have all necessary dependencies installed. If not, install them using:
npm install

Start the local server:
npm start
3. Go to http://localhost:3000 in your web browser to see the site running locally. 

### Deployment with Vercel
The project is deployed on Vercel, a platform for frontend deployments. 