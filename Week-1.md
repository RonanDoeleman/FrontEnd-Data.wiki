# 📕 Logbook
## Week 1
In this week the goal was to learn how we could retrieve data from an external dataset and create an interactive visualisation with this data. We also learned what svg files are and what they are made up of. We used keyframes to manipulate and animate the svg's.

## Day 1

The first day we had a presentation about svg's. How are these files made up of and how do they work. The first assignment was to create your own svg and try to use keyframes to manipulate and animate the svg. I first started to work in React because later on this course we had to learn that anyway. The installation went quite easy for me luckily.

Here is a piece of my code:

SVG:

<img width="571" alt="Screenshot 2021-11-15 at 14 23 20" src="https://user-images.githubusercontent.com/56078226/141791669-7a5afa65-57ff-4585-843e-994fc27c7b05.png">


CSS:

<img width="488" alt="Screenshot 2021-11-15 at 14 23 55" src="https://user-images.githubusercontent.com/56078226/141792038-4849be90-84f8-40c9-8334-5e08a0d07bc0.png">


Output:

![Screenshot 2021-11-15 at 14 44 20](https://user-images.githubusercontent.com/56078226/141792231-3caeb0f5-f7bf-471c-9575-5b1edd2d84e7.png)

![Screenshot 2021-11-15 at 14 44 15](https://user-images.githubusercontent.com/56078226/141792327-e4322700-f8f0-4f38-8709-cc0b6593cfa5.png)

As you can see here is that the shape and position of the svg changes overtime. The possibilities are endless and you can be as creative as you want to be!


***

## Day 2

The next day we had a presentation about d3, Data-Driven Documents. We had an example of someone who used data from a weather api and made an interactive visualisation with it. The goal was to create our own barchart with data from an own chosen api or the dataset from week 1.

For me this was actually quite frustrating to make because it did not work the way i wanted to. Implementing d3 and get it to work did not go smooth. I thought i downloaded it in the right way but it still would not output data. After asking someone else he said i made a silly mistake. I imported the d3 library in the wrong manner. Luckily, when we fixed it it worked.

***

## Day 3 & 4

On the third day i tried using data from an external api and tried to make an visualisation with it. This did not go too well. Even though i watched a lot of video's it gave an error that it could not retrieve data from the api. That's why i first tried to make something with d3 using data from a local data.json file. But this till would not work like it should work. Then i tried making something with data i implemented myself. So the data was real but i rewrote it locally. This finally worked and i created my first d3 barchart.

Barchart:

![Screenshot 2021-11-11 at 16 49 55](https://user-images.githubusercontent.com/56078226/141794777-f1e7ed2f-87dd-4305-badc-712d51c9177c.png)


Code:

<img width="862" alt="Screenshot 2021-11-15 at 15 02 49" src="https://user-images.githubusercontent.com/56078226/141794985-c3326197-9caf-4742-a057-5ee3ce0e972d.png">

<img width="929" alt="Screenshot 2021-11-15 at 15 04 27" src="https://user-images.githubusercontent.com/56078226/141795180-f71ae4d5-4169-4236-a610-31fd9d823cde.png">


## Day 5

Since i only got data from an own made array of data, i now tried to link an api with data to display. This was quite challenging for me because i have had never done it before. I used the same api as i used in the functional programming course. The pokemon api. 

<img width="1270" alt="Screenshot 2021-11-17 at 16 12 08" src="https://user-images.githubusercontent.com/56078226/142227192-dbbc3645-82c7-4b68-8406-1d7378df94a5.png">

<img width="795" alt="Screenshot 2021-11-17 at 16 12 28" src="https://user-images.githubusercontent.com/56078226/142227358-d58b8413-8598-4be6-96fe-9351c0dc78c5.png">

![Screenshot 2021-11-18 at 14 43 26](https://user-images.githubusercontent.com/56078226/142426588-3ff0a220-410c-4fdb-aa20-1dfff587dfac.png)

With this code above i finally made a simple barchart with data i got from the pokemon api! Where i got stuck was when i tried to retrieve the data from the api. It would still be in the promise function and i could not get it visualized with d3 code. I then wrote a function getPokemonData(pokemons) to get all the info about the pokemons i needed and so i could use it afterwards with d3. Now finally i got it to work.