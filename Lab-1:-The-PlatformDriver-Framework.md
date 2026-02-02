# Intro

This lab is a continuation of Lab 0. It builds upon the previous work in Lab O. 

Using the same pattern for installing the Listener agent in the previous lab, install the Platform Driver Agent and the Fake Driver agent. If you have time, attempt to install the option SQL Historian agent.

#### Install a Platform Driver

Read [Platform Driver — VOLTTRON 9.0.4 documentation](https://volttron.readthedocs.io/en/main/agent-framework/driver-framework/platform-driver/platform-driver.html#)

Install the agent: `vctl install services/core/PlatformDriverAgent --config services/core/PlatformDriverAgent/platform-driver.agent --vip-identity platform.driver`


Start the agent; see example of how an agent is started in the Install Listener Agent section. 

#### Install a Fake Driver

Read [Fake Driver — VOLTTRON 9.0.4 documentation](https://volttron.readthedocs.io/en/9.0.4/agent-framework/driver-framework/fake-driver/fake-driver.html)

Installing a Fake Driver or any driver that implements the Driver Framework requires some additional steps and is different from how agents are usually installed. It requires the Platform Driver Agent to be installed first. 

Refer to [Fake Driver — VOLTTRON 9.0.4 documentation](https://volttron.readthedocs.io/en/9.0.4/agent-framework/driver-framework/fake-driver/fake-driver.html#installation) on installing a Fake Driver. 

Or follow these steps:

0. Navigate to the root of the repo
1. Stop the Platform Driver agent:`vctl stop <UUID of Platform Driver Agent`
2. Run `mkdir config`
3. Copy fake config to config: `cp examples/configurations/drivers/fake.config config/` 
4. Copy fake data file to config: `cp examples/configurations/drivers/fake.csv config/`
5. Add the files to the Config Store: `vctl config store platform.driver devices/campus/building/fake config/fake.config` and `vctl config store platform.driver fake.csv config/fake.csv --csv`
6. Start the Platform Driver agent and Listener Agent
7. View the logs in `volttron.log` which is located in the root level of your repo. You should see data being displayed from the Listener Agent, which is listening to all data being sent to the Message Bus. 



#### Install an SQL Historian (OPTIONAL)

Read: [SQLHistorian — VOLTTRON 9.0.4 documentation](https://volttron.readthedocs.io/en/develop/volttron-api/services/SQLHistorian/README.html)

Install an SQL Historian that uses sqlite as its database. 

Install the prerequisite sqlite3: `sudo apt install sqlite3`

On your own, install and start an SQL Historian agent that uses an sqlite database. 


## Troubleshooting

* If you don't shutdown Volttron correctly, then you might not be able to restart it because the port that Volttron needs to use is already in use by another program, most likely the old Volttron that you didn'd shutdown correctly. If this happens, find the volttron process that is still running and manually kill it: 

```
ps -A | grep volttron`

# outputs something like:  6899 pts/0    00:00:00 volttron
# use the PID number on the left and kill it

kill -9 6899
```

