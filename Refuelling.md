The refuelling system consists of 2 (technically 3) stations and a supply train.

# Fuel Priority

Both stations in the system include a constant combinator sending the current priorities for different fuel items. By default, it looks like this:

![image](https://github.com/user-attachments/assets/b0af76f8-bcba-405a-869e-d7cd9f2a3a99)

This includes some common vanilla, non-DLC-exclusive fuels.
The fuels with the lowest values will be prioritised.

# Changing Fuel Priority

If you want to use a different fuel item be it from vanilla or a mod, you'll need to add it here. To change the order of priority, simply adjust the values.
You don't need to change this every time, all included constant combinators share the same signal group, so modifying one will affect them all globally.

What you do have to change on each station (and preferably update the blueprint as soon as you do so you don't have to repeat it later), is to add a condition to the highlighted decider combinator on the `Refuelling Stations`:

![image](https://github.com/user-attachments/assets/56361e88-6a59-4cbb-8f60-77ffd0302bc6)

You want to set the value to be equal to `8*[stack size]`, for example we can add carbon from space age:

![image](https://github.com/user-attachments/assets/ab001636-2b41-4004-ade0-a192f711d3e2)

# Fuel Supply 

![image](https://github.com/user-attachments/assets/01ded452-e6eb-4f94-a5bf-60c46f874690)

This is the home of the supply train. You're unlikely to need more than 1 per planet.
There are two chests:
- one takes items delivered via a belt and acts as a buffer for loading up the supply train.
- the other is used for storing old fuel brought back by the supply train (more on that later). In general, all fuel that doesn't match the highest priority fuel present in the buffer will be removed from the buffer and supply train and move here.
From this point onwards, you need to find a way to handle that old fuel somehow. You can just store it in a bunch of chests until you get robots to redistribute it.

Additionally, if a fuel with higher priority reaches the scanned belt, the inserter will first clear the belt of the old fuel before starting to pick up the better one. The old fuel won't be loaded into the supply train and instead will go to the chest for all fuel.

https://github.com/user-attachments/assets/7370180c-72fb-4558-ad7e-116b3467fe68


# Refuelling Station

![image](https://github.com/user-attachments/assets/a121e85f-14a2-4f8f-aa30-b33dd8e8ca60)

This is the actual refuelling station. It consists of two stations:
- Fuel Supply Requester - this is used exclusively by the supply train when delivering fuel
- [Group] Refuelling - this is where your trains will go to refuel.

When building this blueprint you're asked to set the group:

![image](https://github.com/user-attachments/assets/a5c4e2f4-052c-4d4c-8062-cf72765d9034)

This only applies to the `Refuelling Station`. Only trains in the same group will be able to refuel here.
The `Fuel Supply Requester` station is exempt from this, and a single supply train with a single `Fuel Supply Provider` can supply all `Fuel Supply Requesters` regardless of the group their `Refuelling Station` is assigned to.

After building the `Refuelling Station`, you will want to extend it by adding the `fuelling` and `skip wagon` blueprints:

![image](https://github.com/user-attachments/assets/daac17d8-0847-41dd-a388-d3f253df3e12)

If there's 8 or less stacks in the `Refuelling Station`'s buffer, the Refuelling Station will close and the `Fuel Supply Requester` will open. Afterwards, a supply train will be dispatched with a cargo of fuel to resupply the station. If it brings fuel of higher priority than the one already present at the station, all of the old fuel will be loaded back on the supply train and brought back to the `Fuel Supply Provider` station and deposited in the second chest.

https://github.com/user-attachments/assets/1ec0f00c-d74b-4b85-b178-65bf74d902f2

_(forgive the compression - 10mb upload limit)_

Trains will enter the `Refuelling Station` when low on fuel. If higher priority fuel is present in the station than in the locomotive, the locomotive will be emptied of the low-priority fuel and filled with the high-priority one instead.

https://github.com/user-attachments/assets/9242fa0c-f8e9-46f7-839b-e02855370b30

