![ThisDate Logo](https://github.com/RussEbbing/ThisDate/blob/master/ThisDateClock128x128.png)

Welcome to the ThisDate wiki!

## News, Status, and Updates

### November 2020

Between my day job, home modelling projects, and hiding from COVID-19, I never expected to be away this long. 
Winter is setting in and the days are getting shorter so I am expecting to have time to update this library.  

A few things on the list:
* Upgrade solution from Visual Studio 2017 t0 2019
* Upgrade from NetStandard 2.0 to 3.1 (latest)
* Update dependencies
* Investigate suggestion, bug fixes if any. (I only got one).
* Add more test cases
* Add Canadian Government calendar, I live in SE Michigan so Canada is just the river. Toronto is assume!
* Mexico? I used to work in the motor industry, I have friends I miss in Mexico.  
* Maybe look at a calendar across the pond towards Europe?
* I've heard India's calendar is tricky, maybe there?
==> The reason for all the new calendars is to find missing patterns in the library.

* Add or update code for building Date/Time dimension tables which is what started this project in the first place.  
* Add target for Framework 4.8 to www.nuget.org.

Send ideas, bugs, thoughts to RussEbbing@gmail.com


### January 2019 

##### ThisDate meets multi-target Frameworks
*    Net Standard 2.0
*    Net Core App 2.2, 2.0
*    Net Framework 4.7.2, 4.6, 4.5

##### Add ThisDate's logo, thank you Chandler for the art! 

##### Add simple convenience method: 
public DateTime ToLastTick(this DateTime date)
{
   return date.Date.AddDays(1).AddTick(-1);
}

example: 
var date = date.Now.ToLastTick();    // DateTime to the last tick of Now.

var findRegiterDate = getSomeDate();
var r = Dates.Where(s => s.CreateDateTime.IsBetweenEqual(registerDate.Date, registerDate.ToLastTick()); 
// Returns all records on the same date as findRegiterDate.
    

### November 2019 Initial Release
We just released! Babies here!
  Released to GitHub October 30, 2018
  Released to Nuget November 18, 2018


### What Next

##### Add more defined calendars
Perhaps Canada, Mexico, India, Ukraine. However the objective is not to attempt to build every possible calendar for every possible country and corporation in the world. Rather this effort is to prove out, or seek out weaknesses ThisDate's pattern configuration algorithms.  

##### Considering a digital signature
$$$, kinda hard to explain away spending money on a cert for a non-developer spouses.

##### Date/Time Dimension table generator?
ThisDate can build a ridiculously detailed date and time tables of 68 or so columns. In fact this functionality is already available in the GitHub repository. This project however was never thought to go open source and so will likely need code usability work to be done before it is presented on NuGet.    


I am always open for ideas, thoughts, improvements, or offer help.
-Russ