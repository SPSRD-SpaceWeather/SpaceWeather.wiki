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
## Dst index (real-time) plot using web scraping technique from Kyoto Dst web
1. Beutyfulsoup is used to scrape https://wdc.kugi.kyoto-u.ac.jp/dst_realtime/presentmonth/ and 
2. Save the data to kyotob.csv file. 
![image](https://user-images.githubusercontent.com/115136118/194526372-ca3cf3cf-92a6-4559-a9d6-a9319c1863b8.png)
3. Reading the data with pandas to change it to data frame and 
4. After it is changed into the data frame we use matplotlib to plot the data frame
5. Then display the real time data hourly from kyoto dst

### Image Links and YouTube video link
1. inserting the links to pyqt labels 
![image](https://user-images.githubusercontent.com/115136118/194527346-076aae2b-7ced-472d-81b9-9f7290fbf272.png)
2. It will update and send request at a certain time to the website and it use pyqt web class 
![image](https://user-images.githubusercontent.com/115136118/194527491-4b8ccd1d-5434-4963-a035-dfcc29c4d4c8.png)
![image](https://user-images.githubusercontent.com/115136118/194527618-3c199c3d-8737-4bc5-a84e-63e4febcc5ef.png)





