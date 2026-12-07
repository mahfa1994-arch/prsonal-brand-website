# Faezeh Afra · Personal website

A single-page personal site for Faezeh Afra, an Agile and AI Transformation professional. It introduces her work, collects expanded articles, and gives visitors a way to get in touch or request a conversation.

## Preview

Open `dist/index.html` from the Git checkout or `index.html` from the downloadable source archive in a browser. The page uses plain HTML, CSS and a small inline script. You can preview it without installing dependencies, running a server, buying a domain or signing into a hosting provider.

## Edit the site

| Area | Where to edit |
| --- | --- |
| Name, role and introduction | The page title, description, and hero near the top of `index.html` |
| Header logo and browser-tab icon | The embedded PNGs in the header link and the favicon link in the page head |
| About | The section with `id="about"` |
| Strategy coordination | The case study in the section with "id=strategy-coordination" |
| Articles | The professional writing in the section with "id=articles" |
| Blog | Personal reflections in the section with "id=blog" |
| Contact and booking | The panels with `id="contact"` and `id="book"` |
| Colors, typography and spacing | The inline `<style>` block. Color variables are defined under `:root`. |

To add an article, copy a story block and give it a unique, descriptive `id`. Update the title, topic, description, full text and any source link. Keep the `<details>` and `<summary>` elements so readers can expand the story by keyboard or touch. Links such as `index.html#okr-playbook` open the referenced article automatically.

## Color palette

Mint (#90DCCA) highlights the Explore articles button and colors the contact panel. Lemon (#FAEB95) appears behind the hero portrait and highlights the Explore articles hover state, and amber (#F5C46B) marks the booking panel. Warm off-white and dark ink support readability.

## Content and sources

The first five articles expand publicly accessible posts and are editorial drafts for Faezeh to review. The sixth offers practical guidance on creating an OKR playbook. The library reflects the posts accessible during drafting. Additional posts can be added from a LinkedIn export or from links and text supplied by Faezeh.

- [AI and team capacity](https://www.linkedin.com/posts/faezehafra_aitransformation-futureofwork-leadership-activity-7497744471367806977-OA2f)
- [A birthday retrospective](https://www.linkedin.com/posts/faezeh-afra_scrummaster-birthday-retrospective-activity-7229217812534210560-olzv)
- [Agile communities in Iran](https://www.linkedin.com/posts/faezeh-afra_%D8%A7%D8%B3%DA%A9%D8%B1%D8%A7%D9%85-okr-%D8%A7%D8%AC%D8%A7%DB%8C%D9%84-activity-7251981272908988417-0_F3)
- [An internet blackout in Iran](https://www.linkedin.com/posts/faezehafra_iran-war-activity-7447324170075389952-jA4X)
- [Remembering Mahsa Amini](https://www.linkedin.com/posts/faezeh-afra_all-women-in-our-country-are-mahsa-existed-activity-7110948737614532609-LsTU)

## Contact and booking

Both buttons currently point to [Faezeh’s LinkedIn profile](https://www.linkedin.com/in/faezehafra/). For a meeting, visitors send a message proposing times and include their time zone. To enable direct scheduling, replace the `href` in the booking panel with a verified scheduling URL, then revise the button and instructions to match. The site has no contact form, server-side storage, analytics, or scheduling integration.

## Review and publish

1. Open the latest `index.html` on a phone and desktop or resize the browser. Confirm the page fits, text remains readable and the menu works.
2. Open each article, check its source link, then open a direct article link and confirm it expands.
3. Check contact and booking links. Confirm the bio and article wording before making the site public.
4. Commit the reviewed files to GitHub. A repository stores the source and its change history. To share the website at a web address, deploy `index.html` to a static host. Use the host’s address while learning the workflow. A custom domain can be added later.
5. For future updates, edit locally, preview, commit, and deploy the reviewed commit through the same host.

A previous private Sites upload stalled. The standalone HTML remains usable and there is no verified live deployment.


## Git history

Commit each finished website change with a short message that describes what changed. Run `git log --oneline` in the project checkout to find a commit. Run `git show COMMIT` to inspect it. To bring back an earlier version of the page, run `git restore --source=COMMIT -- dist/index.html`, preview it, and commit the restoration. Replace `COMMIT` with the hash from the log.