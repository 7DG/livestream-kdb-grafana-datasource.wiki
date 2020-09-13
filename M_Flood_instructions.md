# ssr_variables demo #

- Install grafana for windows as usual on local machine (Recommend installing again in a different location to normal install).
- Download grafana github repo (https://github.com/grafana/grafana/archive/master.zip)
- Copy entire folder over install dir (so any github files overwrite default grafana files, same as TorQ-FSP over TorQ)
- grafana-master -> Grafana/grafana
- Clone livestream-grafana-ws repo to plugins folder as you would for any other plugins (https://github.com/7DG/livestream-kdb-grafana-datasource)
- Enter this repo (cd livestream-kdb-grafana-datasource)
- Checkout ssr_variables branch (git checkout ssr_variables)
- Build the branch ('grunt' at command line if grunt is installed)(as of 2020.09.13 I just updated dist so you shouldn't need to do this)
- Re/start grafana-server to pickup new plugin + install (can do in Task Manager 'Services' tab)
- variables should now work on plugin
- I have added a load of console logging to this to help you look through the variable insertion code and see how it works.
- N.B. the variable insertion code is terrible and needs to be cleaned up dramatically at some point.

Demo:
- Load the q script I probably remembered to send into a q session on your machine
- It will generate a terrible fake quote table with equidistant times (10 sec interval) over the last 6 hours or so (recommend using TorQ instead)
- Go to datasources, add a connection to kdb+ with host: 'localhost:6501'
- Save and test
- Make a new dash
- Add a "Custom" variable called targetsym with values: `` `MSFT,`IBM,`HPQ,`AAPL ``,  and with Multi-value selected.
- Add a panel that is a Free-form Query with 
-   Function: select time,sym,bid from quote where sym in $targetsym
-   Time Column:time
-   Use Grouping:True, Grouping Column:sym
- Add another panel and create the equivalent using the Built Query (Where: Expr: sym in $targetsym)
- Could also add another custom variable called "selectcol" that has value "bid,ask", and set Select to $selectcol
- Can then choose to select bid or ask from that variable (from, Time Column and Group by are also supported I think)
- Use conflation, set Units to Miliseconds, set Duration to $__interval_ms ($__interval_ms is a global variable in grafana)
- Under query options (in line with datasource selector) set Max data points to 50 or w/e
- It will now automatically scale the query to match the time window selected
- Change the time window to larger/smaller, notice the gap between data points will scale with the time zone (will always show 50 datapoints or w/e per sym)
- Don't think anyone at AquaQ is aware of this auto-scale feature with variables, it is really useful if the client is changing time windows (show it during demo)
- I have also added prototype support for $__from, $__to, and $__interval (__from and __to will output "(`timestamp${num_of_ns_timestamp})", $__interval outputs a string of the interval (e.g. "1m", "30s", "1h" etc)
- If you look at console with F12, I've added a fair amount of logging already

# Required development
Currently the ssr_variables plugin gets the current variables(instVariables) from this.templateSrv.getVariables(). This function isn't present in templateSrv in standard installs.

First fix: create a function that takes templateSrv as an argument and extracts all the variables in an identical manor to getVariables(). (N.B. I think with a standard grafana install the templateSrv object contains more useful information w.r.t variables)

Second fix: try to get getVariables() hook to work through package management. I think there are some grafana/data or grafana/plugins packages that contain these hooks. I have never been able to get this to work though.