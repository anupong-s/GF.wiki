var jimp = require('jimp');

function base64Thumbnail(mimeType) {
        return new Promise((resolve, reject)=> {
            let buffer = Buffer.from(mimeType.data, 'base64');
            jimp.read(buffer).then((result) => {
                if(!result) {
                    return resolve({ geoLocation: null, thumbnail: null });
                }

                let tags = result._exif.tags;

                // Get datetime of image
                var dateTaken = moment.unix(tags.DateTimeOriginal)
                                .add(-7,'hours')
                                .format('YYYY-MM-DD HH:mm:ss');


                let geoLocation = null;
                if (tags.GPSLatitude && tags.GPSLongitude) {
                    geoLocation = {latitude: tags.GPSLatitude, longitude: tags.GPSLongitude};
                }

                resizeImage(result).then((base64) => {
                    return resolve({geoLocation: geoLocation, thumbnail: base64});
                });

            }).catch((err) => {
                return resolve({ geoLocation: null, thumbnail: null });
            });
        });
    }
