# Product showcase

Independent products I design and build, written up as case studies. Each one covers what is complete today, what is planned, the architecture, the main engineering decisions, how it is tested and how it is deployed.

The source code is private. These pages describe the products for reading. They do not include code.

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="products/magnetmiles.md"><img src="screenshots/magnetmiles-board.jpg" alt="MagnetMiles magnet board with sample cities"></a>
      <h3>MagnetMiles</h3>
      <p>Turns the cities you have visited into a fridge board, a world map and a shareable travel recap. Local-first, with optional Google sync.</p>
      <p><b>Public web MVP</b> · <a href="https://travelfridge.netlify.app/">Live demo</a> · <a href="products/magnetmiles.md">Case study</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="products/subtrackerrr.md"><img src="screenshots/subtracker-landing.jpg" alt="SubTracker landing page with a renewal timeline"></a>
      <h3>SubTracker</h3>
      <p>Shows what renews next and what subscriptions cost in total. Analyses bank CSV files on the device, so the file is never uploaded.</p>
      <p><b>Private beta</b> · <a href="https://subtrackerrr.netlify.app/">Live demo</a> · <a href="products/subtrackerrr.md">Case study</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="products/fitvalue.md"><img src="screenshots/fitvalue-landing.jpg" alt="FitValue landing page showing cost per gym visit"></a>
      <h3>FitValue</h3>
      <p>Works out what each gym visit costs and whether the membership is still worth keeping. Deliberately narrow in scope.</p>
      <p><b>Web MVP</b> · <a href="https://ritualgymtracker.netlify.app/">Live demo</a> · <a href="products/fitvalue.md">Case study</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="products/outthere.md"><img src="screenshots/outthere-planner.jpg" alt="OutThere planner asking for a starting point and time window"></a>
      <h3>OutThere</h3>
      <p>Recommends same-day trips that fit a time window, counting the drive out, the visit, the drive back and a safety reserve.</p>
      <p><b>Pre-beta</b> · <a href="https://outthereee.netlify.app/">Live demo</a> · <a href="products/outthere.md">Case study</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/applytrackly-card.svg" alt="ApplyTrackly" width="100%">
      <h3>ApplyTrackly</h3>
      <p>A local-first Chrome extension for saving jobs and tracking applications on a Kanban board. Imports are previewed first and can be re-run without creating duplicates.</p>
      <p><b>Not yet in the Chrome Web Store</b> · No public demo · <a href="products/applytrackly.md">Case study</a></p>
    </td>
    <td width="50%" valign="top"></td>
  </tr>
</table>

## How to read the case studies

Every case study has the same sections. **Completed** lists what the current release does. **Planned or not in the default experience** lists work that is documented but not shipped, or that sits behind a feature flag. Where a document says a feature is out of scope, it is listed as out of scope.

## How this was verified

- Live demo links were checked for an HTTP 200 response and for a page title that matches the product.
- Screenshots were taken from the public demos in a clean browser session with no account signed in. Only sample data appears in them.
- Technology stacks, CI steps and deployment details were read from each project's manifests, workflow files and documentation.
- Statuses match the labels on [buraktomruk.com](https://buraktomruk.com).

Statuses describe the state today. None of these products is presented as production-ready.

## Related

- Portfolio: [buraktomruk.com](https://buraktomruk.com)
- Resume: [buraktomruk.com/resume.pdf](https://buraktomruk.com/resume.pdf)
- GitHub profile: [github.com/buraktomruk](https://github.com/buraktomruk)
