# Floor Plan 3

## Node Map

<img width="600" height="350" alt="L_Factory_3 Node Map" src="https://github.com/user-attachments/assets/0fe951e9-79d9-418b-8499-052324b48a7f" />

<img width="600" height="350" alt="L_Factory_3 Node Map Level 1" src="https://github.com/user-attachments/assets/e2d2f612-f2e3-4fb1-bf75-948b3f0c3ac0" />

<img width="600" height="350" alt="L_3 Storage Room" src="https://github.com/user-attachments/assets/a16cac04-c7b9-4faf-b94b-3ecac2b0e59d" />

## Factory Loading Bay and Outside Moodboard

<img width="800" height="500" alt="Beige   Grey Aesthetic Moodboard Photo Collage (1)" src="https://github.com/user-attachments/assets/5bdbbf9e-1c03-41c4-a9a0-ede735b1a5b4" />

# Third Iteration
## Spawners
### Laboratory
<img width="1147" height="550" alt="image" src="https://github.com/user-attachments/assets/ed7b9773-e206-4691-998d-7c68112ab165" />

I added another weapon option in the Laboratory to include a bit more variety to this spawn which should help players starting off the round if they prefer a particular weapon.

### Trucks
<img width="1167" height="741" alt="image" src="https://github.com/user-attachments/assets/b7c9c30d-e2b1-4d9f-b610-3bf346213f91" />

My outside area was half complete and really missing something on the right side. From many suggestions, I created a larger truck mesh and placed a few outside the building. The corner truck will work as a spawn location with the surrounding trucks housing various weapons and health "deliveries". The trucks are placed to provide cover for spawning players and allow two directions to travel. I also created the truck headlights with a luminous material to create a light source. The truck spawn area creates a rivalry against the cargo container spawn, both having various weapons at spawn and optimal cover to fight between with areas to advance and defend.

<img width="772" height="741" alt="image" src="https://github.com/user-attachments/assets/b6c03d2e-2d30-41c4-8208-8c19f4f32840" />

I updated the pre-existing truck at the loading bay with the new truck mesh and added a teleporter to connect one of the trucks further around the outside area and a truck in the loading bay to an additional entrance to the building.

<img width="908" height="452" alt="image" src="https://github.com/user-attachments/assets/e0ac3cb2-649b-4f52-86d5-7175ffb56c05" />

### Storage
<img width="614" height="443" alt="image" src="https://github.com/user-attachments/assets/82cf54e5-3422-4d0a-b2b8-4ef1b2ac4456" />

I felt the storage area was quite close to the main room, so I had moved the room a little further away and added a corridor connecting them. This corridor is themed from a warehouse style corridor, with brighter lights, narrow metallic passage and sharper corners. 

<img width="1023" height="491" alt="image" src="https://github.com/user-attachments/assets/bbdcdad2-a82a-4405-9b2f-d9e67e564a58" />

Some people had reported that they found it difficult to manoeuvre around the items on the shelves, especially getting to shelves without planks. To combat this issue, I have added additional planks to the room reaching more shelves as well as another ramping plank leading up the levels.

## Weapons and Health
### Sniper
<img width="768" height="645" alt="image" src="https://github.com/user-attachments/assets/e8afe550-9e74-4d4c-844e-f621e8791269" />

A common subject on my feedback report talked about wanting an additional weapon, some more variety in the weapons or even wanting something better for long ranged attacks. I decided to create a sniper, using the rifle format, increasing the damage and reducing the ammo capacity making the reload take longer and more frequent. I create a skeletal mesh using the rifle with a pistol sitting on top to the rifle as it looked like a scope.

I placed this weapon in harder to reach locations that are higher up as they would be more relevant at these locations and hopefully entice more people to explore these areas.

### Grenade Launcher
<img width="726" height="708" alt="image" src="https://github.com/user-attachments/assets/07cafdfb-5093-477c-bc75-68134495af31" />

The other weapon I created was a grenade launcher. For this weapon, I create a static mesh the replicate a grenade launcher with a cylindrical base. I had used the grenade ability to fire a grenade and adjust the cooldown to be more frequent than the throw grenade ability. 

This weapon, like the sniper, is placed in special, more hidden location for players to find the more powerful weapon such as a truck or atop the assembly line platform walkway.

### Abilities

A common issue that was arisen was about melee being overpowered so I had lowered it to a weaker amount. I had also removed the grenade function as I felt it made the grenade launcher to be unnecessary so removing this function makes a powerful ability harder to come by and needed to be found.

## Metal Panels
<img width="853" height="792" alt="image" src="https://github.com/user-attachments/assets/27908a59-0418-43dc-99ed-e8efb7b94039" />

I have gotten the metal panels suspended my rails to move along the rails using splines. They move 2000 unreal units along the rail, as this is the distance between each panel, after this, they loop through the spline, transforming back to the original location, seeming as they seamlessly move along the rail.

On a couple metal panels, I have placed teleporters on them as if they are being transported, taking you to the other side of the assembly room.

## Assembly Line
<img width="1146" height="841" alt="image" src="https://github.com/user-attachments/assets/01d6ee4f-a1ff-4f20-a2a7-8ba5f2e596a6" />

Along the assembly line, I have placed more weapon pick up, including a greater variety, along the assembly line as well as a couple health pick ups evenly spread across. I also have the aforementioned sniper on the highest level as well as the walkway.

As the moving panels travel through the assembly line, I created gaps in the assembly line to simulate the panels breaking through the line.

<img width="1289" height="661" alt="image" src="https://github.com/user-attachments/assets/d01aaca0-2c6e-412f-a923-daf34573fa10" />

I have improved upon the walkways next to the assembly line but creating another one on the adjacent side and surrounded them with rails surrounding them to appear more realistic. In addition to this, I have a couple rails to be fallen off to seemed damaged fitting the theme of a broken down, malfunctioning factory.

On the far side of the walkways, there is a grenade launcher as this is a far away location that takes a level to commitment to reach.

## Lift
<img width="660" height="591" alt="image" src="https://github.com/user-attachments/assets/530fb5bd-0b53-4fb3-939c-314094c409dd" />

Similar to how the metal panels move, the lift follows a spline to raise and lower. I programmed to move along the timeline at a staggered rate to represent a malfunctioning element with the lift breaking down part way. I feel this would be better to use than teleporters as I don't want to overuse them.

## Decals

<img width="855" height="294" alt="image" src="https://github.com/user-attachments/assets/135746e2-8ff2-49f4-95a8-f7a0cfbe4fd0" />

I have used decals to create signs around my level, highlighting entrances to rooms such as the storage area, laboratory or exits using a fire exit sign.

<img width="499" height="426" alt="image" src="https://github.com/user-attachments/assets/49563b6a-a8b0-4ad0-b517-12c181dd9d61" />

One of the decal signs I have used is a "Days without incident" sign starting at a high number, after 30 second (an amount of time I feel likely to have a fight start with enough time for people to notice the original sign). After this time, the decal will fade with another decal on the layer underneath with the number underneath saying 0 as the incident has occurred. 

<img width="1164" height="626" alt="image" src="https://github.com/user-attachments/assets/5d03d29f-8d26-4e48-9c9c-94c17067ac03" />

On the outside of my building, I am using decals to represent graffiti, a common sight on factories, particularly older ones. I've gather a large range of different art designs to decorate the exterior.  

## Lighting
<img width="837" height="459" alt="image" src="https://github.com/user-attachments/assets/2b2b335a-e23f-4277-9bec-d5636c5888b8" />

I had changed the lighting of the level to represent a darker evening theme. I chose this as I thought the evening would be a more appropriate time for the level, suggesting that the players have broken into the factory after hours for their match.

This resulted in the level becoming quite dark around areas but nicely highlighted the truck headlights. To appropriately light up my level, I have added a couple light sources into the environment.

### Lampposts

To light the outside, I have created a lamppost static mesh with the same material I used for the truck headlights to create a realistic lamppost look. I also added a point light to create a light source under the lamppost. I placed these, dotted around the outside area.

### Spot Lights
<img width="643" height="543" alt="image" src="https://github.com/user-attachments/assets/394c0fd6-fb5f-490d-9162-437d9dd00184" />

To light the inside areas, I created a spotlight static mesh, placed spotlights light sources inside them and lined them along the ceiling.