# acarsdec
It is available here: https://sourceforge.net/projects/acarsdec/
Run **daemon-acars.php**, it's a UDP server that will listen on the port configured by **install/index.php**.
Then run acarsdec:

    acardec -N 127.0.0.1:9999 -r 0 131.525 131.550 131.725

(where 127.0.0.1 is the server where **daemon-acars.php** is running, and 9999 the port configured in **install/index.php**)

# acarsdeco2
It is available here: http://xdeco.org/?page_id=42
Run **daemon-acars.php**, it's a UDP server that will listen on the port configured by **install/index.php**.
Then run acarsdeco2:

    acardeco2 --udp 127.0.0.1:9999 --freq 131525000 --freq 131550000 --freq 131725000

(where 127.0.0.1 is the server where **daemon-acars.php** is running, and 9999 the port configured in **install/index.php**)

# SBS-3
You can use **install/index.php** to configure a Acars SBS-3 source. The script **scripts/daemon-spotter.php** will get data.