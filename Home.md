## Forms Processing / Webservices

- [A simple Html Form & Using Ajax](https://www.pschatzmann.ch/home/2022/10/07/tinyhttp-a-simple-form-using-ajax/)
- [Storing Html on an External Server](https://www.pschatzmann.ch/home/2022/10/08/tinyhttp-storing-html-on-an-external-server/)


## Extensions

### [ExtensionStream](https://pschatzmann.github.io/TinyHttp/html/classtinyhttp_1_1_extension_stream.html)
This is the most generic Extension. It implements the Arduino Stream functionality: Instead of writing to Serial you can write to a ExtensionStream object and look at the streamed output in your web browser. You can define the (e.g. html) header and footer information.

[Example](https://github.com/pschatzmann/TinyHttp/blob/main/examples/serverStream/serverStream.ino)


### [ExtensionESPTask](https://pschatzmann.github.io/TinyHttp/html/classtinyhttp_1_1_extension_e_s_p_task.html)
The server expects doLoop() calls in the Arduino loop(). This process extension starts an ESP32 Task, and does these calls automatically in the background.

[Example](https://github.com/pschatzmann/TinyHttp/blob/main/examples/serverWithTask/serverWithTask.ino)

### [ExtensionLoggingStream](https://pschatzmann.github.io/TinyHttp/html/classtinyhttp_1_1_extension_logging_stream.html)
You can setup a easy logger that can be accessed with a Webbrowser.

[Example](https://github.com/pschatzmann/TinyHttp/blob/main/examples/serverLog/serverLog.ino)

### [ExtensionMusicFileStream](https://pschatzmann.github.io/TinyHttp/html/classtinyhttp_1_1_extension_music_file_stream.html)
MP3 files do not contain any header information, so their content can be pushed to browsers, even if we are in the middle of the stream. This process extensions processes mp3 files in a directory sequentially and writes the actual content to all open browser requests.

[Example](https://github.com/pschatzmann/TinyHttp/blob/main/examples/serverMP3/serverMP3.ino)

### [ExtensionSD](https://pschatzmann.github.io/TinyHttp/html/classtinyhttp_1_1_extension_s_d.html)
Provides access to files on a SD drive.  

[Example](https://github.com/pschatzmann/TinyHttp/blob/main/examples/serverSD/serverSD.ino)

### [ExtensionSDStreamed](https://pschatzmann.github.io/TinyHttp/html/classtinyhttp_1_1_extension_s_d_streamed.html)
Provides access to files on a SD drive. The file content is streamed back in small chunks, therefore __huge files__ are supported! 

[Example](https://github.com/pschatzmann/TinyHttp/blob/main/examples/serverSD/serverSD.ino)





