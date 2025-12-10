# Development Process

1. **Tilemap**
- Created a row of ground blocks at the bottom of the world
- Placed Mario at starting position

2. **Mario movement**
- Added left/right movement
- Implemented jump with gravity for smooth movement
- Added collision detection with ground

3. **Boss**
- Added Boss class at higher position
- Boss moves horizontally
- Boss shoots downward fireballs at Mario

4. **Side Fireballs**
- Added SideFireball class
- Fireballs spawn from left and right at ground level
- Collision kills Mario and triggers Game Over

5. **Problems & Solutions**
- Mario jump caused lag → solved with gravity
- Fireball collisions → implemented simple Actor intersection detection
- Game Over logic → Greenfoot.stop() used