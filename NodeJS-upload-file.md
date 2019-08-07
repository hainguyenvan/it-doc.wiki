* API
```
var validate = require('express-validation');
var Joi = require('joi');

var thirdparty = require('../third-party');

module.exports = function (router) {
    router.route("/upload").post(thirdparty.upload);
```

* thirdparty.upload
```
// lib convert price to words of en
const numberToText = require('number-to-text')
require('number-to-text/converters/en-us');

var sizeOf = require('image-size');
var multer = require('multer');
var sharp = require('sharp');
var Config = require('./config');

var Storage = multer.diskStorage({
    destination: function (req, file, callback) {
        callback(null, "./src/public");
    },
    filename: function (req, file, callback) {
        callback(null, file.fieldname + "_" + Date.now() + "_" + file.originalname);
    }
});

exports.resizeImage = function (urlImage) {
    return new Promise((fulfill, reject) => {
        if (urlImage === undefined || urlImage === null) {
            fulfill('');
        }
        let arrStr = urlImage.split('/');

        // get thumbnial
        let nameThumbnail = 'resize_300x300_' + arrStr[arrStr.length - 1];
        let image = 'src/public/' + arrStr[arrStr.length - 1];
        sizeOf(image, function (err, dimensions) {
            if (err) {
                console.log('err : ', err);
                fulfill('');
                return;
            }
            let sizeImg = {};
            if (dimensions.width >= dimensions.height && dimensions.width > 300) {
                sizeImg.width = 300;
            }
            if (dimensions.height >= dimensions.width && dimensions.height > 300) {
                sizeImg.height = 300;
            }
            if (dimensions.width <= 300 && dimensions.height <= 300) {
                sizeImg.height = dimensions.height;
                sizeImg.width = dimensions.width;
            }
            sharp(image).resize(sizeImg).toFile('./src/public/' + nameThumbnail, function (err) {
                if (err) {
                    console.log('err : ', err);
                    fulfill('');
                }
                let thumbnail = Config.HTTP_SERVER + '/' + nameThumbnail;
                fulfill(thumbnail);
            })
        });


    })
}


var upload = multer({
    storage: Storage
}).array("file", 3); // Field name and max count

exports.upload = function (req, res) {
    upload(req, res, function (err) {
        if (err) {
            console.log('err : ', err);
            res.send({
                status: 500,
                msg: err
            });
            return;
        }
        let img = Config.HTTP_SERVER + '/' + req.files[0].filename;

        // check type image
        if (req.files[0].mimetype.indexOf("image") >= 0) {
            // insert thumbnial
            let firstThumbnail = 'resize_300x300_' + req.files[0].filename;

            sizeOf(req.files[0].path, function (err, dimensions) {
                if (err) {
                    console.log('err : ', err);
                    res.send({
                        status: 500,
                        msg: err
                    })
                    return;
                }
                let sizeImg = {};
                if (dimensions.width >= dimensions.height && dimensions.width > 300) {
                    sizeImg.width = 300;
                }
                if (dimensions.height >= dimensions.width && dimensions.height > 300) {
                    sizeImg.height = 300;
                }
                if (dimensions.width <= 300 && dimensions.height <= 300) {
                    sizeImg.height = dimensions.height;
                    sizeImg.width = dimensions.width;
                }

                sharp(req.files[0].path).resize(sizeImg).toFile('./src/public/' + firstThumbnail, function (err) {
                    if (err) {
                        console.log('err : ', err);
                        res.send({
                            status: 500,
                            msg: err
                        })
                    }
                    let thumbnail = Config.HTTP_SERVER + '/' + firstThumbnail;
                    res.send({
                        status: 200,
                        data: {
                            img: img,
                            thumbnail: thumbnail
                        },
                        msg: 'Success !'
                    })
                })
            });
        } else {
            res.send({
                status: 200,
                data: {
                    img: img
                },
                msg: 'Success !'
            })
        }
    });
}



// convert number price to words
var mangso = ['không', 'một', 'hai', 'ba', 'bốn', 'năm', 'sáu', 'bảy', 'tám', 'chín'];
function dochangchuc(so, daydu) {
    var chuoi = ""; chuc = Math.floor(so / 10); donvi = so % 10;
    if (chuc > 1) { chuoi = " " + mangso[chuc] + " mươi"; if (donvi == 1) { chuoi += " mốt"; } }
    else if (chuc == 1) {
        chuoi = " mười";
        if (donvi == 1) {
            chuoi += " một";
        }
    }
    else if (daydu && donvi > 0) {
        chuoi = " lẻ";
    }
    if (donvi == 5 && chuc > 1) {
        chuoi += " lăm";
    }
    else if (donvi > 1 || (donvi == 1 && chuc == 0)) {
        chuoi += " " + mangso[donvi];
    }
    return chuoi;
}

function docblock(so, daydu) {
    var chuoi = ""; tram = Math.floor(so / 100); so = so % 100;
    if (daydu || tram > 0) { chuoi = " " + mangso[tram] + " trăm"; chuoi += dochangchuc(so, true); }
    else {
        chuoi = dochangchuc(so, false);
    }
    return chuoi;
}

function dochangtrieu(so, daydu) {
    var chuoi = ""; trieu = Math.floor(so / 1000000); so = so % 1000000;
    if (trieu > 0) {
        chuoi = docblock(trieu, daydu) + " triệu"; daydu = true;
    }
    nghin = Math.floor(so / 1000); so = so % 1000; if (nghin > 0) { chuoi += docblock(nghin, daydu) + " nghìn"; daydu = true; }
    if (so > 0) {
        chuoi += docblock(so, daydu);
    }
    return chuoi;
}

function docso(so) {
    if (so == 0)
        return mangso[0]; var chuoi = "", hauto = ""; do {
            ty = so % 1000000000; so = Math.floor(so / 1000000000);
            if (so > 0) { chuoi = dochangtrieu(ty, true) + hauto + chuoi; }
            else { chuoi = dochangtrieu(ty, false) + hauto + chuoi; } hauto = " tỷ";
        }
    while (so > 0); return chuoi.trim();
}

exports.convertNumberToWords = function (req, res) {
    let num = req.body.num;
    if (num.toString().length > 12) {
        res.send({
            status: 500,
            msg: 'overflow'
        });
    } else {
        let wordsEN = numberToText.convertToText(num).toLowerCase();
        let wordsVI = docso(num);
        let words = {
            en: wordsEN.charAt(0).toUpperCase() + wordsEN.slice(1),
            vi: wordsVI.charAt(0).toUpperCase() + wordsVI.slice(1)
        }
        res.send({
            status: 200,
            msg: 'Success',
            data: words
        });
    }
}

exports.replaceAll = function(search) {
    return search.replace(new RegExp("'", 'g'), "''");
```