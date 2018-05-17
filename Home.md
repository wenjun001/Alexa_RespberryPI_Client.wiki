Welcome to the Alexa_RespberryPI_Client wiki!

# Run Alexa Client on RasberryPI 

Following setup on Alexa website but need your pay attention is:

* Use Rasberry pi so file for snowboy 


* ./configure --disable-shared



* cd /home/wma/sdk-folder/sdk-build && cmake /home/wma/sdk-folder/sdk-source/avs-device-sdk -DSENSORY_KEY_WORD_DETECTOR=OFF -DGSTREAMER_MEDIA_PLAYER=ON -DPORTAUDIO=ON -DPORTAUDIO_LIB_PATH=/home/wma/sdk-folder/third-party/portaudio/lib/.libs/libportaudio.a -DPORTAUDIO_INCLUDE_DIR=/home/wma/sdk-folder/third-party/portaudio/include && make


* cd /home/wma/sdk-folder/sdk-build &&  ./SampleApp/src/SampleApp Integration/AlexaClientSDKConfig.json  /home/wma/sdk-folder/sdk-source/avs-device-sdk/KWD/inputs  DEBUG9
