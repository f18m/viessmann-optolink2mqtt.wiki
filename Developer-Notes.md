To easily develop this project, I found useful to:

1. expose from my development workstation (which is not so close to the Viessmann device!!) the git folder of this project as Samba export

2. install Samba client on the SBC computer that is physically located near to the Viessmann device

3. mount the optolink2mqtt folder from the SBC computer via Samba

4. SSH into the SBC and then run:

```
python -m venv ~/mydev-venv
source ~/mydev-venv/bin/activate

export OPTOLINK2MQTT_CONFIG=/etc/optolink2mqtt.yaml # or wherever you have scp'ed the config file

cd <parent-folder>/viessmann-optolink2mqtt-SAMBA-SHARED
pip install -r requirements.txt # just to get all dependencies installed
python -m src.optolink2mqtt.main 
```

Of course after first time, you only need the last few steps:

```
export OPTOLINK2MQTT_CONFIG=/etc/optolink2mqtt.yaml # or wherever you have scp'ed the config file

source ~/mydev-venv/bin/activate
cd <parent-folder>/viessmann-optolink2mqtt-SAMBA-SHARED
python -m src.optolink2mqtt.main 
```