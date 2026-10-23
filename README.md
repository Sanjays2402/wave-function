# Wave Function Collapse 🌊

Interactive visualizer for the Wave Function Collapse algorithm. Watch as tiles are placed one by one with constraint propagation.

![Screenshot](screenshot.png)

## Features

- **Step-by-step mode** — Observe each collapse and propagation
- **Auto-play** — Watch the algorithm run at adjustable speed
- **Click to collapse** — Manually choose cells to collapse
- **Entropy visualization** — See which cells have the fewest options
- **Hover tooltips** — View entropy values and possible tiles for any cell
- **5 tile types** — Deep water, water, sand, land, forest
- **Adjacency rules** — Tiles can only neighbor compatible types
- **Contradiction tracking** — See when the algorithm hits dead ends

## How It Works

The Wave Function Collapse algorithm starts with every cell in a superposition of all possible tiles. At each step:

1. Find the cell with the lowest entropy (fewest options)
2. Collapse it to a random valid tile (weighted by neighbor compatibility)
3. Propagate constraints to neighboring cells
4. Repeat until all cells are collapsed

## Usage

Open `index.html` in any modern browser. No build step required.

## License

MIT

## Terms & Disclaimer

By using this project you agree to the following.

- **No warranty.** This software is provided "as is", without warranty of any kind, express or implied, including merchantability, fitness for a particular purpose, and non-infringement.
- **No liability.** To the maximum extent permitted by law, the author and contributors are not liable for any claim, loss, or damage (direct, indirect, incidental, or consequential, including lost data or profits) arising from its use.
- **Your responsibility.** You use it at your own risk and are responsible for complying with the laws that apply to you.
- **Third parties.** Names, logos, APIs, and services of others belong to their owners and are used for identification only; no affiliation or endorsement is implied.
- **Your statutory rights.** Nothing here limits rights that cannot be waived by agreement, including under consumer-protection laws in the USA, Canada (including Quebec), and India (Consumer Protection Act, 2019).
- **License.** Use, copying, and distribution are governed by the [LICENSE](LICENSE) file; if anything here conflicts with it, the license controls.

## Content, Assets & Fair Use

- **Original work.** Unless noted otherwise (including below), the code, text, design, and images in this repository were created by the author.
- **Libraries, fonts, and icons.** Third-party libraries, fonts (for example Google Fonts), and icon sets belong to their creators and are used under their own licenses; see the dependency manifests and each source for terms.
- **Logos, brands, and screenshots.** Third-party names, logos, and screenshots appear only to identify or describe their products (nominative use). They remain the property of their owners and do not imply affiliation or endorsement.
- **Ideas and inspiration.** Where this project is inspired by another product, game, or idea, it is an independent implementation. It borrows only general ideas, mechanics, or styles, which are not anyone's exclusive property, and is meant to contain no third-party code or artwork used without permission.
- **Fair use and fair dealing.** Any third-party material is used in limited ways for purposes such as education, research, review, commentary, or identification, relying on fair use in the USA (17 U.S.C. § 107), fair dealing in Canada (Copyright Act, ss. 29–29.2), and fair dealing in India (Copyright Act, 1957, s. 52), where they apply.
- **Concerns and takedown requests.** If you own rights in something here and believe it is used improperly, [open an issue](https://github.com/Sanjays2402/wave-function/issues) or contact the author through their GitHub profile with a link to the material and your claim. It will be reviewed promptly and credited, changed, or removed as appropriate. You may also use GitHub's DMCA process.
- **Contributions.** By contributing, you confirm you have the right to submit your contribution and agree it is licensed under this repository's license.
- **Website.** The project site has its own [Terms](https://sanjays2402.github.io/wave-function/terms.html) and [Fair Use](https://sanjays2402.github.io/wave-function/fair-use.html) pages.
