# Source for the example screenshots

These pages hold the interactive tools, answer sheet and progress chart shown in the examples, written the way the skill tells Claude to build them. `host.css` stands in for the colors and controls Claude's chat provides, so the pages open on their own in any browser. Open a page and try it, or add `#demo` (tools) or `#demo-submitted` / `#demo-partial` (answer sheet) to the address to load the state shown in the screenshots.

The screenshots were taken with Chrome in headless mode at 2x, for example:

```bash
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new --hide-scrollbars \
  --window-size=728,772 --force-device-scale-factor=2 --virtual-time-budget=2000 \
  --screenshot=interactive-tool.png "file://$PWD/compound-tool.html#demo"
```
