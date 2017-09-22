Getting traces from a Rigol Oscilloscope(linux)


https://github.com/RoGeorge/DS1054Z_screen_capture (also captures csv files)
https://www.teuniz.net/DSRemote/


http://www.ni.com/white-paper/7255/en/

vxi11 is a good start for network based applicance
https://github.com/python-ivi/python-vxi11


	Python 2.7.12 (default, Nov 19 2016, 06:48:10) 
	[GCC 5.4.0 20160609] on linux2
	Type "help", "copyright", "credits" or "license" for more information.
	>>> import vxi11
	>>> instr =  vxi11.Instrument("10.16.82.186")
	>>> print(instr.ask("*IDN?"))
	RIGOL TECHNOLOGIES,MSO1104Z,DS1ZC184050237,00.04.04.SP1