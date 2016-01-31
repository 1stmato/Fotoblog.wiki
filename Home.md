# Welcome to the Fotoblog wiki!

![foto blog](http://img.ephoto.sk/data/users//19112/photos/eb1234e4fe3a4efacbf2c3d5342ece449a3452c2.jpg)

### Authors
Martin Horváth(396525) & Michal Mašír(436357)

### Overview
This Fotoblog is a improved blog, with additional functionality like organizing posts with images into albums. Every user can create and manage his own albums, populate them with images, with custom tags and advanced comment options, witch can be always allowed, allowed after validation or completely forbidden. Post owner can hide/show content of comments and if after validation mode is selected, comments, have to be validated by post owner. Comments can be liked and disliked. Users can manage their profiles thanks to **devise** gem, posts can be filtered by tags, and you can also view all users images and images he has rated in the past. Also comments are color labeled Green for current users comments, red for invalidated and yellow for hidden comments.


### Technical highlights:
* [Amazon S3](https://aws.amazon.com/s3/) storage used for archiving images, thanks to Herokus image cache policy
* [Ancestry](https://github.com/stefankroes/ancestry) gem used for recursive comment display used, this enables thread hierarchy 
* [Paperclip](https://github.com/thoughtbot/paperclip) gem used for image upload, combined with Amazon S3
* [Ratyrate](https://github.com/tabish-saleem-nxb/ratyrate-rails) gem used for image rating

### Installation/administration:
Just pull the repositary, run "bundle install" and then run "rake db:migrate". This basic configuration is set up ready for Heroku hosting, and Amazon s3 storage. 
