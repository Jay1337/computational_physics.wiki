Goal: Our goal in this lab was to introduce us to basic plotting and visualization functions. In this lab we were introduced to a variety of different visualization techniques and functions, like plotting, polar plots, histograms, and 3D plots.

Overview: In this lab we used matplotlib and numpy which were essential, as in order to plot anything onto a graph these are needed. This lab was broken up into different parts where we learned about how a modulo(%) function works, and read data of a file then plotted said data as well as well as creating visualization plots for it. The visualization plots created included plots such as a polar plot, displaying an image, creating a line of best fit with data, histogram of data, a multipanel plot, and a 3D plot. In the first section we learned modulo(%) returns the remainder of the division problem. We then created a function to indicate when a number is even and when it's odd, as well as making sure it would justify that when we type letters it will tell us to enter a number. 
![image](https://github.com/user-attachments/assets/a6a8264b-6ba2-4a52-98f8-1215f1b874a2)
![image](https://github.com/user-attachments/assets/7035f680-b24a-4dea-8c05-4c60e9d0cf28)

In the next section we were given data in a file and then plotted said data. For this we had to download the data in which we used wget, and then we needed code that would read our data, so we used np.loadtxt. This code takes it in and then assigns a variable for the data. The data has two columns so we set the first one to be the temperature and the second column to be the magnitude in the code that will be shown. We then created a plot with certain x and y ranges on the graph, inverted x-axis, and y-axis, as well as created labels for specific points of the graph. We added alpha into our main plt.plot to control how clearly you can see the stars more individually than when running it, where we can adjust the alpha number from 0-1. After creating this graph, we created another one using the same features, but instead we did it using the scatter plot method. This is done by plt.scatter(x,y,c=color) We did our color by the temperature of the star. 
![image](https://github.com/user-attachments/assets/82fb186b-f4f7-4bc8-9809-747db3efe29e)
![image](https://github.com/user-attachments/assets/373cd62d-dc5b-4733-bc36-fea750fdd6c1)
![image](https://github.com/user-attachments/assets/015ba003-0502-42d1-8e3f-b7100ae7bbbd)
![image](https://github.com/user-attachments/assets/bb342595-5032-4714-84a8-5032ec8a266a)

For our next section we were given an example of how to create a polar plot that we needed to fill in, where we created an array of radial values and angles. For the next example, we were given half the code to create a polar plot of the sine and cosine of theta with some of the code being there. For this we made r be sintheta and r2 be cosinetheta having the plot be in polar it needs to have subplot_kw = {'projection':'polar'} which creates the graph to be polar. The next section was to learn how to display an image using matplotlib. Using !wegt to download the file, which is a Linux command, and then using image.imread(image name) to display the image. This is also able to be done with Google, where we have to import a module for Google colab, which is from google.colab import files then you have to upload = files.upload() so you can choose a file or import a downloaded image from Google. To show any image we use plt.imshow(); to print it which creates a variable(X) for your image.imread(file name) to make it easier to print.
![image](https://github.com/user-attachments/assets/3eb1936c-73a8-4cb4-a90c-92ba6246b292)
![image](https://github.com/user-attachments/assets/8593dfee-af37-4755-bdf0-c6eb59108c23)
![image](https://github.com/user-attachments/assets/62174a77-80b8-4327-bd10-c0896bd74fd2)
![image](https://github.com/user-attachments/assets/0f8a9172-e390-447b-acf9-c2c0c7e7855b)
![image](https://github.com/user-attachments/assets/98b44fd2-6219-46f0-92ba-a4bb737d9393)
![image](https://github.com/user-attachments/assets/79bf9494-19ba-43c2-89f2-2425a92a2ec3)
![image](https://github.com/user-attachments/assets/11251910-ab7c-4fb7-a1fe-44e0ff4474f1)

For our next two sections in the lab we had to fill in some parts of the code to create a line of best fit and a histogram. In the line of best fit, one of our most important lines in the code is np.polyfit; which creates the line of best fit itself. The histogram code was also given where we had to fill in some parts and we got introduced to np.random.normal(), which generates a random normal distribution in our code. For this code we are generating 1500 and creating it into a histogram and in order to do so we must use plt.hist(). For the histogram, we added visual lines so that we could see the average of the numbers and two other dotted lines of the average + standard deviation and average - standard deviation.
![image](https://github.com/user-attachments/assets/e1916d19-61a1-462a-82ee-5967d6abddf6)
![image](https://github.com/user-attachments/assets/9684060d-55d5-461c-83e4-bf5d0833ad60)
![image](https://github.com/user-attachments/assets/4bc2f33c-38b5-49b9-a2f6-f3d71d6c1bdc)
![image](https://github.com/user-attachments/assets/d2c57f35-e8da-47e4-85dd-2ab1203f82b3)
![image](https://github.com/user-attachments/assets/0236768a-ec3a-4f8b-a4af-3e1c176ddb8a)

The last three sections were here to teach us how to create different kinds of plots, such as Multipanel plotting and 3D plotting, and then any plot of our interest. With creating a Multipanel plot we use plt.subplot(nrow,ncol,nplot), which displaces where the graph will be located when looking at it. This means that there could be a total of two rows and two columns(so 2x2), which it can only contain four graphs and you can set up the plt.plot how you would set up every other. For creating a 3D plot we used plt.axes(projection ='3d') where the plt.axes is used to try and place its axes so when putting the projection 3d our graph create will have its axes in 3d format.
![image](https://github.com/user-attachments/assets/b7a480cd-09e5-457a-92b0-9dc615d47d29)
![image](https://github.com/user-attachments/assets/b46215c7-e689-44f6-925b-9d60a6628719)
![image](https://github.com/user-attachments/assets/b04dd507-44d0-40c8-b697-036fce86032e)
![image](https://github.com/user-attachments/assets/eba46ea4-1290-4ee5-9cf9-6f393e60dd81)
![image](https://github.com/user-attachments/assets/6a2e6dc8-5cba-4cbd-9d4f-38ebef242fe1)