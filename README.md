# Maextro S800 showroom

[Open the interactive showroom](https://maextro-s800-megatrustcompany.asserjobsearch.workers.dev/)

[![Maextro S800 front view](assets/car/exterior-front.webp)](https://maextro-s800-megatrustcompany.asserjobsearch.workers.dev/)

A Flutter configurator for buyers importing a Maextro S800 to Alexandria, Egypt. Choose a variant, preview paint and cabin finishes, then see how changes in freight or exchange rates affect the estimated total in Egyptian pounds.

## Try a build

1. Compare variants in **Specs** and choose a configuration.
2. Switch finishes to see the matching vehicle photography.
3. Open **Order** and adjust the cost assumptions. The estimate includes freight, duty, VAT, clearance and margin. Confirm the figures with the dealer before ordering.

## Run locally

Use Flutter with Dart 3.9 or a compatible newer 3.x release.

```sh
flutter pub get
flutter run -d chrome
```

Run `flutter test` for the widget tests. The Flutter source targets web, Android, iOS and macOS.

## Code guide

| Component | What to look for |
| --- | --- |
| [Vehicle data](lib/data/car_data.dart) | Trims, prices, finish options, dealer details and cost assumptions |
| [Pricing model](lib/models/car.dart) | Conversion from RMB to the itemized EGP estimate |
| [Selection state](lib/state/selection.dart) | How a buyer’s choices carry across screens |
| [Rates service](lib/services/rates.dart) | Exchange rate updates |
| [Screens](lib/screens) | Gallery, configuration and ordering |
| [Engineering notes](ENGINEERING.md) | Photography, responsive design, architecture and specification sources |

The Cloudflare configuration serves the static build in [public](public). See [wrangler.jsonc](wrangler.jsonc) for the deployment settings.
