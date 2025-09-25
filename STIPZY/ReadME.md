# STIPZY 

Planning to satisfy your long-term objective but you’re fed up of EMIs? You’ve come to the right place. We’ll make your short-term investment planning easy.
	STIPZY is a tool that tells you how much money you’ll need to invest in order to satisfy your long-term objective.
	Just tell us what’s your goal, how much it costs, by when you want to achieve it, how much lumpsum amount you possess, what amount you can invest every month and how much returns you are expecting. That’s it, we will suggest if you’re on track or you need to change the investment plan.
You can take a look at the code below 

**Here's the code**

```python
import pandas as pd
from datetime import datetime
from dateutil import relativedelta
import numpy_financial as npf

#Inputs
print ("Goal")
goal = input("Enter the name of the product, objective, asset, etc : ")

print ("Current Date")
cdate_string = input("Enter today's date in YYYY-MM-DD format: ")
cdate = datetime.strptime(cdate_string, "%Y-%m-%d").date()

print ("Target date")
tdate_string = input("Enter date on which you want to achieve the goal or buy the product in YYYY-MM-DD format: ")
tdate = datetime.strptime(tdate_string, "%Y-%m-%d").date()

print ("Amount")
amount = float(input("Enter the cost of the objective or product: "))

print ("Lumpsum")
lumpsum = float(input("Enter the lumpsum amount you currently have for reserved for the objective: "))

print ("Installment")
installment = float(input("Enter the amount you can invest every month: "))

print ("Priority")
priority = int(input("\n1.Very high priority \n2.High priority \n3.Neutral \n4.Low priority \n5.Very low priority \nChoose your priority of achieving the objective or buying the product: "))

print ("Returns")
while True:
    returns = float(input("Enter the percentage of returns you are expecting from the investments: "))
    if 1 <= returns <= 100:
        returns = (returns/100)/12
        break
    else:
        print ("Percentage value needs to be between 1 to 100. Please enter the expected returns value between 1 to 100")
        continue

inflation = 5

#calculations
#time
delta = relativedelta.relativedelta(tdate, cdate)
day = (tdate - cdate).days
months =  delta.years * 12 + delta.months
years = day/365

#bucket
if months < 3:
    bucket = "Less than 3 months"
elif months >= 3 and months <= 36:
    bucket = "3 months to 3 years"
else:
    bucket = "More than 3 years"

#fv
fv = round((amount*(1+inflation/100)**years)-lumpsum,2)

#sip 
returns = (10/100)/12
import numpy_financial as npf
pmt = npf.pmt(returns,months,lumpsum, -fv, when='end')

sip = max(0.0, abs(float(pmt)))

#monthly funding gap
mfg = installment - sip 

#Insights
#Action Insight
if mfg >= 0:
    ai = "On Track and have surplus of Rs."
else:
    ai = "Short fall of Rs."

pmfg = abs(round(mfg,2))
#Tweak - Risk
if mfg<0 and priority<=2:
    tr = "It is better to consider TMF/Corp Bonds"
else:
    tr = "There is no need of taking additional risk"

#Tweak - Time 
if mfg<0 and priority>=4:
    tt = "but after 6-12 months"
else:
    tt = "On expected date"

#Tweak budget
if mfg<0:
    tb = "you need to rework the budget or increase the lumpsum amount"
else:
    tb = "It is a great financial plan"

print (day,months,years,bucket,fv,sip,mfg)
#Outputs
df = pd.DataFrame(columns=["Objective","Objective Cost","Lumpsum","Current Monthly Investment","Priority","Inflation Rate","Days left","Months left","Years left","Period Category","Inflation Adjusted Need","Required monthly investment","Funding Gap"])
df.loc[len(df)]=(goal,amount,lumpsum,installment,priority,inflation,day,months,years,bucket,fv,sip,mfg)
print (df.head().T)

# Giving summary of the plan and suggesting.
print ("SUMMARY")
print ("As per your current plan of investing in",goal,".","You are",ai,pmfg,"and",tr,".","So you can invest in",goal,tt,".",tb,".")
```
