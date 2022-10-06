Welcome to the SpaceWeather wiki!
# Form creation and sample form
1. create a design for the form in Qt designer. 
![pyqt-form](https://user-images.githubusercontent.com/115136118/194311888-c10cd40a-b445-4ad9-9348-3cdca6c527aa.png)
2. Change the designer auto-generated code to python script using pyuic5

3. Install libraries :- PyQt5 , Matplotlib, cartopy, BeautifulSoup.
4. To work with cartopy the installation is a bit different. install it with conda package manager.
   There are guide lines in  there website. https://scitools.org.uk/cartopy/docs/latest/installing.html follow the link.
5. To extract downloaded file I used patool which it also have dependencies like gzip or 7z.
6. After TEC ionex data extracted put it into arrays and plot the data. as time changes in an hourly manner the plot 
   also changes in the form. 
![ionex-tec](https://user-images.githubusercontent.com/115136118/194337672-5a7bd148-afd1-4dfc-954c-eb17ce21db7e.png)

