based on https://community.volumio.com/t/guide-setup-i2c-control-for-es9018k2m-dac-with-volumio-2/11830

#### 1 Install Volumio
   set I2S DAC to ‘on’ and choose ‘generic i2s dac’ as the DAC. Reboot to make it work
#### 2 Check that a DAC is recognized (listing as ‘hifiberry’)

    sudo apt-get install device-tree-compiler

must show card1 as something like:

    card 1: sndrpihifiberry [snd_rpi_hifiberry_dac], device 0: HifiBerry DAC HiFi pcm5102a-hifi-0 [HifiBerry DAC HiFi pcm5102a-hifi-0] Subdevices: 1/1
There might be another one, for example, card 2.
#### 3. add hardware volume control through I2C. First add a dummy volume control:

    sudo nano /var/lib/alsa/asound.state
add these lines at the end (there may already be a similar block called state.sndrpihifiberry, can just replace that)

    state.sndrpihifiberry {
	control.1 {
		iface MIXER
		name Digital
		value.0 99
		value.1 99
		comment {
			access 'read write user'
			type INTEGER
			count 2
			range '0 - 99'
			tlv '00000001000000080000000000000032'
			dbmin 0
			dbmax 4950
			dbvalue.0 4950
			dbvalue.1 4950
		}
	}
    }
then run

    sudo alsactl restore 1
(If there was card 2, then restore 2)
(There may be errors, but they shouldn't affect the operation, just continue with the installation.)
to load the new digital mixer.
check it shows up by running:

    amixer -c 1
(If there was card 2, then amixer -c 2) it should show a mixer called 'Simple mixer control ‘Digital’ ,0 better to reboot reaspberry
#### 4. Go to ‘Playback options’ on the webinterface
select ‘Hardware’ under mixer type, and select the just created ‘Digital’ mixer. Save the settings. Now the mixer control works but does not do anything yet as we have not linked it to the I2C bus yet. This is done with a python script.
#### 5. install the python I2C library called smbus.
Also dont forget to activate resampling to 32 bit.

    sudo apt-get install python-smbus i2c-tools
#### 6. create a python script

    nano /volumio/app/plugins/system_controller/i2s_dacs/scripts/ES9018K2M_I2C_Volumio.py
(copy everything from the file ES9018K2M_I2C_Volumio.py)
#### 7. give rights

    sudo chown -R volumio:volumio /volumio/app/plugins/system_controller/i2s_dacs/scripts
#### 8. install dependencies:

    sudo apt update
    sudo apt install python3-venv python3-pip
    cd /volumio/app/plugins/system_controller/i2s_dacs/scripts
Let's activate it

    source venv/bin/activate
Now the prompt has changed to (venv)
Install packages

    pip install websocket-client smbus2
    pip install RPi.GPIO
Deactivate venv:

    deactivate
if there are errors

    cd /volumio/app/plugins/system_controller/i2s_dacs/scripts
    source venv/bin/activate
    which python
    python --version
    pip list
(The pip list should include websocket-client and smbus2 and RPi.GPIO. If they're not there:

    pip install websocket-client smbus2 RPi.GPIO
#### 9. Create a Systemd unit for autostart

    sudo nano /etc/systemd/system/es9018k2m.service
(copy everything from the file es9018k2m.service)

    sudo systemctl daemon-reload
    sudo systemctl enable es9018k2m.service
    sudo systemctl start es9018k2m.service
    sudo systemctl status es9018k2m.service
    sudo journalctl -u es9018k2m.service -f

