# Needs
- Register assets
- Work with build tools
- Enqueue assets

#Proposal

- 3 files:
  - The AssetsManager, used by plugins to add their assets to a common registry
  - The AssetsExporter, that would provide a json based register of all registered assets to build tools, on demand, via wp-cli.
  - The AssetsRenderer, that would be used to render the asked assets markup in the page.
- The exporter and render would also have interfaces to make them easily interchangeable via dependency injection.