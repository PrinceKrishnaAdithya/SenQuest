# SenQuest — 2D Java Story Adventure

**SenQuest** is a fully custom-built 2D Java game featuring an animated world, smooth player movement, interactions, quests, and a dynamic storyline.  
Designed without any external engines, SenQuest uses pure Java (Swing/AWT) with a handcrafted rendering loop and game architecture.

---

## Features

### Real-Time Rendering Engine
- Custom game loop built using **Canvas** and **BufferStrategy**.  
- Smooth frame-by-frame animations for backgrounds and sprites.  
- Camera system that follows the player across maps.

---

## Gameplay Systems

Before progressing through the world, the game enforces interaction and story rules based on the player's actions:

1. **Collision Detection**  
   Ensures the player cannot walk through obstacles, walls, or restricted areas.

2. **NPC & Object Interaction**  
   Players can interact with NPCs or items using **E**, triggering dialogue or events.

3. **Inventory-Based Story Progression**  
   Certain regions unlock only when required quest items are collected.

---

## Gameplay Modes

SenQuest supports **multiple map regions**, each with its interaction style and difficulty:

| Map Region       | NPC Interaction | Item Collection | Story Progression |
|------------------|------------------|------------------|--------------------|
| **Forest**        | Enabled         | Enabled         | Intro quests        |
| **Village**       | Enabled         | Enabled         | Mid-story events    |
| **Castle**        | Enabled         | Restricted      | Final quests        |

> Each map introduces new challenges, interactions, and storyline events.

---

## How to Play

### Prerequisites
- **Java Development Kit (JDK 17+)**
- Project `src` and `assets` directories

---

### First-Time Setup

1. **Clone or download** the project folder.  
2. Open a terminal inside the project directory.  
3. Compile the game:

   ```bash
   javac -d bin src/game/*.java
4. Run the game

   ```bash
   java -cp bin game.GameCanvas

## Techstack
 - Java (Core Java)
 - Swing & AWT
 - Canvas + BufferStrategy for rendering
 - Custom game loop
 - Object-oriented game architecture


<img width="1920" height="1079" alt="image" src="https://github.com/user-attachments/assets/802878f1-e7c5-4b64-bd39-26a223f91d9e" />
<img width="1501" height="998" alt="image" src="https://github.com/user-attachments/assets/72bb3d5b-6e5b-4d23-9ab9-35bcf05f1748" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/7dd9ecdf-18be-4d30-b95a-714ae8a22f25" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/6f935b91-12ae-4407-8fca-e0745d5177f8" />


