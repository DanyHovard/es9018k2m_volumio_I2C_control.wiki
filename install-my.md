
#### 1 Install Volumio
   set I2S DAC to ‘on’ and choose ‘RPI-dac’ as the DAC. Reboot to make it work
#### 2 Check that a DAC is recognized (listing as ‘sndrpirpidac’)

    aplay -l

must show card2 as something like:

    card 2: sndrpirpidac [snd_rpi_rpi_dac], device 0: RPi-DAC HiFi pcm1794a-hifi-0 [RPi-DAC HiFi pcm1794a-hifi-0]
Reboot:

    sudo reboot
#### 3. add hardware volume control through I2C. First add a dummy volume control:

    sudo nano /var/lib/alsa/asound.state
add these lines at the end (there may already be a similar block called state.sndrpihifiberry, can just replace that)

    state.sndrpirpidac {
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

    sudo alsactl restore
(There may be alsa-lib main.c errors, ignore them, just continue with the installation.)
to load the new digital mixer.
check it shows up by running:

    amixer -c 2
(If there was card 1, then amixer -c 1) it should show a mixer called 'Simple mixer control ‘Digital’ ,0 better to reboot reaspberry
#### 4. Go to ‘Playback options’ on the webinterface
select ‘Hardware’ under mixer type, and select the just created ‘Digital’ mixer. Save the settings. Now the mixer control works but does not do anything yet as we have not linked it to the I2C bus yet. This is done with a python script.
#### 5. install the python I2C library called smbus.

    sudo apt update
    sudo apt install python3-smbus i2c-tools
#### 6. create a python script

    nano /volumio/app/plugins/system_controller/i2s_dacs/scripts/ES9018K2M_I2C_Volumio.py
(copy everything from the file ES9018K2M_I2C_Volumio.py)
#### 7. give rights (for logs)

    sudo chown -R volumio:volumio /volumio/app/plugins/system_controller/i2s_dacs/scripts
#### 8. install dependencies:

    sudo apt update
    sudo apt install python3-venv python3-pip
    cd /volumio/app/plugins/system_controller/i2s_dacs/scripts
lets create venv

    python3 -m venv venv
and activate it

    source venv/bin/activate
Now the prompt has changed to (venv)
Install packages

    pip install websocket-client smbus2 RPi.GPIO
lest double check if all set:

    pip list
(The pip list should include websocket-client, smbus2 and RPi.GPIO)
Deactivate venv:

    deactivate

#### 9. Create a Systemd unit for autostart

    sudo nano /etc/systemd/system/es9018k2m.service
(copy everything from the file es9018k2m.service)
Reload daemon:

    sudo systemctl daemon-reload
Enable service:

    sudo systemctl enable es9018k2m.service
Start service:

    sudo systemctl start es9018k2m.service
At this point you should have working volume control.
If something goes wrong you can check statuses and search for the errors:

    sudo systemctl status es9018k2m.service
    sudo journalctl -u es9018k2m.service -f

#### 10. Install plugins Rotary Encoder II, MPD OLED, IR Remote controller
#### 11. Rotary Encoder II settings:
![alt](https://i.ibb.co/QjMdZLt6/Screenshot-2.png)
pin A gpio: 26, pin B gpio: 13, dial action: Volume, Pushbutton gpio: 6
#### 11. MPD OLED settings:
![alt](https://i.ibb.co/mrdbtfRk/Screenshot-1.png)
display type: SH1106 SPI, I2C/SPI reset gpio: 25, SPI DC gpio: 24, SPI CS line: 0
#### 13. IR Remote settings:
![alt](https://i.ibb.co/2YWLh7WP/Screenshot-3.png)

    cd /data/INTERNAL/ir_controller/configurations
    mkdir AppleRemoteA1156MY
    cd AppleRemoteA1156MY/
    nano lircd.conf
    nano lircrc
