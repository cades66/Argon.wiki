### As you might have seen in Getting Started, there is a custom verification system here.

This system works by requiring members to input a custom key of your choice into the /verify command. When the correct key is sent, it automatically gives them the defined Member role. It's as simple as that!

Where you tell the members the verification key is up to you. In our case, we have it hidden in the center of our rules channel to ensure that they actually read the rules, however you can implement it in any way you want.

In order to use it, it requires you to set the data of both the member role and the verification key (_/setdata verify-key (key here)_ and _/setdata member-role (@Role)_.
