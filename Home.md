Welcome to the tetrapol-kit wiki!


On Debian, I needed libcmocka-dev libcmocka0 libglib2.0-dev

Clone the repository, do what README says.

cd demod

Edit map and calibrate.

./map

Map is a script that picks the strongest channels using rtl_power et fraye alors démodulateurs (demod.py)  sur eux.  Il utilise $PARALLEL channels at once as a maximum, as we are using a Raspberry Pi which cannot process more than 5 channels at once. It does this in a loop as this is intended to be a mobile scanner, but can be used standalone too.

It should capture itself in a loop

gr-osmosdr v0.1.4-48-g86ad5842 (0.1.5git) gnuradio 3.7.9git-84-g6ea8c686
sample rate: 1024000
decim: 64
output sample rate: 16000
samples per symbol: 2
channel[0]: 2766 frequency=392974864, offset=-312500 Hz

channel[1]: 2767 frequency=392987364, offset=-300000 Hz
channel[2]: 2768 frequency=392999864, offset=-287500 Hz
channel[3]: 2832 frequency=393799864, offset=512500 Hz
channel[4]: 2833 frequency=393812364, offset=525000 Hz

Chan 2766 freq err:  -138	freq: -312527.639249
...

Run (hm, in another shell, probably) “bbb” script. It should spit out some files – if not, your receiver does not work. You can just open them and enjoy decoded metadata.


