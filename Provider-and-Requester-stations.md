# Provider Stations
When placing a provider station, you are presented with the following popup:

![image](https://github.com/user-attachments/assets/d3bfb312-a3e3-4ed8-bbd4-d017614c35d2)

Do not treat this as having any sort of default values. Factorio doesn't allow for that properly.
For an explanation of groups, go [here](https://github.com/Opinionated-Blueprints/10-Books-Full-of-Rails/wiki/Groups).
Set `item` to the item the station will provide to the network.
If you're not building a stacker, leave the train limit at 1. If you are, add the number of stacker spots dedicated to this station to the train limit.
Set `Cargo Wagons` to the number of cargo wagons the trains this station will service have.
You can leave `Base Prority` at 50, this is a pretty situational setting that you probably won't ever need to touch.
`Cargo Wagon Slots (modded)` - as the name implies this is for modded cargo wagons, the vanilla ones have 40 slots. If you're playing with a mod that adds different cargo wagons with a different number of slots, this is for you

Here's an example of a properly set up provider station:

![image](https://github.com/user-attachments/assets/94053eaa-cd77-4ee7-a993-75258e2ed925)

`Group` is set to the `Signal 6` virtual signal because I'm using 2-4-0 trains which have a total length of 6.
`Item` is iron ore because that's what the station is for.
`Train Limit` is 2 because I have a single stacker spot set up for this station, so 1+1=2.
`Cargo Wagons` is 4 because I'm using 2-4-0 trains (4 being the number of cargo wagons)
I leave `Base Priority` at 50 because it doesn't really matter here.
I leave `Cargo Wagon Slots (modded)` at 40 because I'm playing vanilla factorio and using the vanilla cargo wagons.

I'd use a similar setup for my crude oil station, but to separate trains for solids and fluids to different groups, I set the group to the uncommon quality `Signal 6` instead:

![image](https://github.com/user-attachments/assets/901b12d6-2538-4593-aff6-a2b524500cdd)


# Requesters

The story for requesters is similar to providers, you get the popup:

![image](https://github.com/user-attachments/assets/467b44ab-6901-4788-b16a-996049267223)

The only difference is now you also have to set how many buffer chests does each wagon have.
Since I'm using 2-4-0 trains, I'll pick this buffer:

![image](https://github.com/user-attachments/assets/00f74785-05e4-48ba-8495-53932079cf03)

After placing it on the `Platform`, I'll place the `Requester Solids` station itself:

![image](https://github.com/user-attachments/assets/a2cca878-e00d-4885-bfdc-f3a95e082ca6)

Each of the cargo wagons in the screenshot has 4 chests next to it, so I'll set `Chests per wagon` to 4. If I had placed the buffer on both sides of the station, it would be 8, and possibly some other number if you chose a different buffer.

And here's a fluid requester for comparison:

![image](https://github.com/user-attachments/assets/a09c2415-952f-4420-9b64-9ce357da28de)

Here I set the storage tanks per wagon to 8, since each wagon is connected to 8 storage tanks

# What do all the circuits do?

In both provider and requester stations, the combinators are tasked with dynamically adjusting the train limit and priority to increase the efficiency of the network. They do this by scanning the contents of the station's buffer and calculating the number of full trains the station can service. For a provider, it will set the train limit to the number of full trainloads currently available, and for requesters, it will be how many more trainloads the buffer can fit. They will not set the train limit above the `Train Limit` cap that you set when placing them.
Both stations will also adjust their priority, by adding to the `Base Priority` the number of trains they can service, so similar to the train limit, but without the cap. This ensures that providers that are most full and requesters that are most empty will be given priority.