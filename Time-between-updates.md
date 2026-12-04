# Time between updates
Unlike Unreal's base timelines, which always tick/update every frame, here the interval in between each update can be set using the "Time Between Updates" parameter.

<img width="678" height="486" alt="image" src="https://github.com/user-attachments/assets/18d446bb-84a1-4071-bfaa-8ce1c12111b1" />


# To update every frame
If you want a timeline to update every frame like in Unreal's base behaviour, you can simply use the world delta seconds as your time between updates.

<img width="693" height="498" alt="image" src="https://github.com/user-attachments/assets/beddf0f1-aac6-4a93-9f9b-8a409dc9178a" />

# Using your own logic
You can use custom logic to change whatever you need the gaps in updates to be at runtime.

<img width="732" height="463" alt="image" src="https://github.com/user-attachments/assets/03d29bd1-38cd-4f12-a1f7-70ba831013c9" />

 > [!NOTE] When updating the time between updates while the timeline is playing, the change will come into effect after the next schedualed tick/update of the timeline.