## What's STR?
>STR is a type of format used on ps1 to play videos!

## How do I make my own STR?
>First you must put your video in the `movies` folder (it must be an mp4), I also suggest you cut the video resolution to be proportional to 4:3, because the video resolution will be 320x240

![movies folder](https://user-images.githubusercontent.com/90409597/236705355-7b5a3b71-bbe7-4282-bd4b-ed2b4256849a.png)

>After that type the command `make -F Makefile.str` and you should be able to create a STR in the `movie` folder

![showing STR file](https://user-images.githubusercontent.com/90409597/236705491-02103fba-410c-4863-ac89-661c767d896a.png)

## How do I make STR play in-game?
>First you must put your str in funkin.xml

![funkin.xml str path](https://user-images.githubusercontent.com/90409597/236705578-4951e9fd-cbea-46d1-8e95-be8eca333b57.png)

>After that open the `movie.c` file which you can find in the `src/psx folder`

![showing movie.c file](https://user-images.githubusercontent.com/90409597/236705672-eedd405b-1bb9-4c22-91c4-e42190ae6922.png)

>Inside that file, all you need to do is put the path of your STR, the `frame count` and when the STR should be played, for example if you want to play the cutscene ugh in bopeebo music, change the `StageId_Max` for `StageId_Bopeebo`

![showing movie.c inside](https://user-images.githubusercontent.com/90409597/236705788-32e33939-fc9a-40ff-8988-03450071f803.png)

>To get the `frame count` value all you need to do is after you use the `make -f Makefile.str` command is copy the `Total Frames` value

![Total Frames](https://user-images.githubusercontent.com/90409597/236706020-fc5f4e74-c838-4761-896e-e22dc2ce53b0.png)

If you've done everything correctly you should be able to use STR perfectly!





