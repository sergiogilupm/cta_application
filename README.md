# CTA APPLICATION
# Author: Sergio Gil

1. Installation instructions
	1.1 Install bundler
	1.2 Install rvm
	1.3 Install ruby version > 2.2.1 (ie rvm --default use 2.4.1)
	1.4 run `gem install bundler`
	1.5 Ubuntu: run `sudo apt-get install libpq-dev`
	1.6 run `bundle install`
	1.7 Install node.js: sudo apt-get install nodejs

2. Required environment variables
	Set the following ENV variables before running the app:
	- `CTA_API_KEY` — API key from the [CTA Train Tracker API](https://www.transitchicago.com/developers/ttdocs/)
	- `GOOGLE_MAPS_API_KEY` — API key from the [Google Maps JavaScript API](https://developers.google.com/maps/documentation/javascript)
