## **Windows tidak muncul di grup ubuntu**

OK, try running this in a terminal to see if you have os-prober:

`sudo os-prober`

If you get a message saying that it isn't installed:

`sudo apt-get install os-prober`

If it runs, make sure the 30_os-prober file is executable. This is the file that actually looks for Windows when you run "update-grub".

`sudo chmod +x /etc/grub.d/30_os-prober`

Then try updating Grub again. If it finds Windows, you will see a message in the terminal as the command runs. Or after you can see the menu entries without booting by running this:

`grep menuentry /boot/grub/grub.cfg`

nb: berjalan untuk boot windows 7 yg hilang. windows 7 keatas belum di coba kemungkinan jalan juga.
<hr>

## **Docker ubuntu 20.04 focal repo error**
Untuk sementara repo pake bionic karena belum ada release resmi untuk 20.04/focal <br>
`$ sudo add-apt-repository \` <br>
   `"deb [arch=amd64] https://download.docker.com/linux/ubuntu \` <br>
   `bionic \` <br>
   `stable"`
<hr>

## **Laravel new command not found**

Ok, I did that and it works:

`nano ~/.bash_profile` 

And paste

`export PATH=~/.composer/vendor/bin:$PATH` <br>
POP OS 20.04 <br>
`export PATH=~/.config/composer/vendor/bin:$PATH`

do `source ~/.bash_profile` and enjoy ;)

Important: If you want to know the difference between bash_profile and bashrc please check this link

Note: For Ubuntu 16.04 running laravel 5.1, the path is: ~/.config/composer/vendor/bin
<hr>
