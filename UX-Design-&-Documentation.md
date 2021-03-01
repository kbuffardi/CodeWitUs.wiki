[Link to interactive wireframes](https://xd.adobe.com/view/85be15dd-4717-4eee-8c21-42591ccf8947-d0ed/), via Adobe XD

# Notes

Wireframes are designed to be responsive, but shown in 1280 x 800

## Landing Page

### Featured Tutorial

1. The *featured tutorial* includes the most prominent display, including:
   * Thumbnail of the tutorial video
   * Title of the tutorial below the thumbnail
   * Tags for its concepts and interests, below the title
   * Name of the author appended to `Codewit.` (e.g. `Codewit.Destiny`)
   * Photo of the author, below their name

2. Thumbnail and title should link to the tutorial page

### Additional Tutorials

The additional tutorials will be shown below the featured tutorial, under the label "Related tutorials" and providing a brief summary of other videos.

1. The horizontal scroll should include **6+ tutorials**, add each of the following until there are at least 6 videos.
   * Any other tutorials that have the same matching **concept** and **interest** (selectors), *sorted by newest video*
   * If there isn't >6 videos, append to the end of the list: videos with the matching **concept** but non-matching **interest**, sorted by newest
   * If there isn't >6 videos, append to the end of the list: videos with the matching **interest** but non-matching **concept**, sorted by newest
   * If there isn't >6 videos, append to the end of the list: *other* videos by the same tutor
   * If there isn't >6 videos, append to the end of the list: five newest videos that don't have matching **interest** *nor* **concept**
2. Clicking on any of the additional tutorials should go to that tutorial page

### Dropdowns

1. **Concept selector** is the first dropdown (showing "If statements"). Interactions:
   * Initially populated by all `Concepts` that have at least one `Tutorial` associated with it, with a random one selected
   * When the user changes the selection, the **Interest selector** should update with only `Interests` that have at least one `Tutorial` associated with it *that also has a matching* `Concept` selected

2. **Interest selector** is the second dropdown (showing "Interest"). Interactions:
   * Initially populated by all `Interests` that have at least one `Tutorial` associated with it that also has a concept matching the current **Concept selector**. If there are multiple available, select one randomly
   * When a user changes the selection, the **Featured Tutorial** should update to reflect the current **Concept AND Interest** selection. If there are multiple `Tutorials` available that match both the concept and interest, then choose the newest-created Tutorial available.

When both dropdowns have been selected, the *featured tutorial* (biggest thumbnail, creator's name and photo, tutorial title, listed concepts and interests) as the newest tutorial (most recently created) that matches both selections.
