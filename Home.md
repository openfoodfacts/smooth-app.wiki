Welcome to the smooth-app wiki!
* [How to build and run the application](https://github.com/openfoodfacts/smooth-app/wiki/Build-and-run-the-app)
* [Mindmap](https://docs.google.com/drawings/d/16NeuCuXpOGFOm-qwcAdu0D9DqkZUirj5YjeSIeCGuqk/edit)
* [Technical overview](https://docs.google.com/document/d/1dOryz657AaAC7feaVMWvzdxB8RQ1Ze8O7PEk1QiJUww/edit#heading=h.u53wgh648h3k)
* [Roadmap(also includes a package to assess tab)](https://docs.google.com/spreadsheets/d/1wOPRO3XYv_a5uO7FypiZ95SOE4LbmGhh_qO73SsxdzU/edit#gid=0)
* [Release checklist](https://docs.google.com/spreadsheets/d/1QALvoxIdFgRCcev87w6WPtUHwztGrX2MCZfKuAARX0s/edit#gid=0)

# Interesting Packages
* https://pub.dev/packages/nutrition (Apple/Google Health bridge)
* https://pub.dev/packages/openfoodfacts (our own package)
* https://pub.dev/packages/nutrientfacts (display a nutrition table)
* https://pub.dev/packages/barcode
* https://pub.dev/packages/gs1_barcode_parser (extract info from GS1 barcodes)
* https://pub.dev/packages/productbarcode (country based on barcode)
* https://pub.dev/packages/flutter_barcode_listener (hardware barcode scanners)
* https://pub.dev/packages/mvbarcodescan (A new Flutter plugin to scan barcode and qrcodes using Google Mobile vision & Apple AVFoundation)
* https://pub.dev/packages/firebase_ml_vision/changelog (it seems that they added x-platform barcode scan without a firebase dep since we last checked) 
* https://pub.dev/packages/esc_pos_utils (for potential cool projects: Basic Flutter/Dart classes for ESC/POS printing. Ticket class generates ESC/POS commands that can be sent to a thermal printer.)
* https://pub.dev/packages/pass_flutter (A Flutter library for getting and reading Apple Wallet passes. Might be useful for 3rd party apps)
### Sentry refresh
For the record, in the `ios` folder I've run:
```shell
pod update
pod install
pod update Sentry
```
