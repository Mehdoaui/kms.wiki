#!/bin/sh


 apt-get update \
  && apt-get -y dist-upgrade \
	&& apt-get install -y wget
	echo "deb http://ubuntu.kurento.org/ trusty kms6" | tee /etc/apt/sources.list.d/kurento.list \
	&& wget -O - http://ubuntu.kurento.org/kurento.gpg.key | apt-key add - \
	&& apt-get update \
	&& apt-get -y install kurento-media-server-6.0 \
  && apt-get -y install gstreamer1.5-plugins-good \
  && apt-get -y install openh264-gst-plugins-bad-1.5 \
  && apt-get -y dist-upgrade \
	&& apt-get clean \
  && rm -rf /var/lib/apt/lists/*