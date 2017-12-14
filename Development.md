# Development

Pull [kaldi-gstreamer-server](https://hub.docker.com/u/shookees/kaldi-gstreamer-server) and login in to it:

    docker run -it shookees/kaldi-gstreamer-server bash

Initially, as you can see from Dockerfile, image's sources and git information for `kaldi`, `gst-kaldi-nnet2-online`, and `kaldi-gstreamer-server` are purged, thus it might be a better idea to modify the Dockerfile to not do so and rebuild the image:

    docker build -t my-custom-kaldi-gstreamer-server .

## systemd

> For a sort of deeper sight on what `systemd` is, see [linux.com guide](https://www.linux.com/learn/understanding-and-using-systemd) how `systemd` unit files are defined, see [DigitalOcean's guide](https://www.digitalocean.com/community/tutorials/understanding-systemd-units-and-unit-files)

`kaldi-gstreamer-server` is managed through `systemd` and the corresponding systemd service files are in *systemd* folder.

These `.service` files have to be put in `/etc/systemd/system`, and enabled (to run when system starts):

    systemctl enable service-name

To start a service manually:

    service service-name start

To check the status of the service;

    service service-name status

## Page's TODOs:

- resolve pathing to actual files in repository