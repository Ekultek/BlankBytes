# BlankBytes

I read on twitter about a small backdoor using Desktop.ini whitespace as a way to hide a c2 domain. I thought that was really cool and wanted to learn how it works. I did it in Rust bc I hate myself. Original post I saw: [https://x.com/blackorbird/status/2088636459628831128](https://x.com/blackorbird/status/2088636459628831128).

### How it works

#### Encoder

Basically the encoder represents individual bits using whitespace.
- The single space character: ` ` represents `0`
- The tab character `\t` represents `1`

Each input is converted into eight bits, an example would be that the ASCII character `h`:
- `h` = `0x68` = `01101000` or;
- `SPACE` `TAB` `TAB` `SPACE` `TAB` `SPACE` `SPACE` `SPACE`

Thus, the resulting character appears as just ordinary whitespace when the file is viewed in almost any text editor.

#### Decoder

The decoder will perform the reverse operation:

```
spaces/tabs
    ↓
binary bits
    ↓
8-bit groups
    ↓
bytes
    ↓
UTF-8 string
```

An example for the decoder:
```
[.ShellClassInfo]
LocalizedResourceName=@%SystemRoot%\system32\shell32.dll,-21769
IconResource=%SystemRoot%\system32\imageres.dll,-183


 		 	    			 	   			 	   			     			  		  			 	   	 				  	 				 		   		  		  	   	 			  		  	   		 				 		 		 	 		    	 		 	  	 		 			   	 		 	 			 	   		  	 	 			  		 			 	    	 			  		  	   		 				 		 		 	 		    	 		 	  	 		 			   	 			  		   		 		 				 		 		 	
```

Although the above example end appears completely blank it actually has the domain: `https://c2.domain-test.domain.com` encoded in it after the marker `\n\n\n`.

### Usage

```
git clone https://github.com/ekultek/BlankBytes 
cargo run -- --file PATH --url URL
```

### Why I found this interesting

Firstly the backdoor was tiny, around ~12KB. Secondly using whitespace stenography was an interesting choice in hiding your c2 domain, it provides an important aspect of what a file _should_ look like compared to what a file _actually_ looks like. Thirdly, I just thought it was a really cool idea and wanted to make a program for it. Enjoy!

### License

MIT
