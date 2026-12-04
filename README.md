# Dubai CommerCity GITEX 2026 webform

A static English and Arabic lead form with the supplied DCC logo and the rotating wireframe background from the DIEZ GITEX 2026 form.

Run `python -m http.server 8000` from this folder and open `http://localhost:8000/` to preview the form. The confirmation page is available at `/thanks/`.

The form accepts `?lang=ar` to start in Arabic. Topic links can preselect an inquiry with `?intent=establish`, `?intent=fulfill`, `?intent=lifestyle`, or `?intent=ecosystem`. Combine both parameters with `&` when needed.

Use the form’s Back button, browser Back, or Android Back to return to the previous step. Escape also goes back when focus is outside an editing control. At the first step, browser Back follows the browser’s normal behavior.

For deployment, publish this folder as the Netlify site root and enable Netlify form detection before deploying. Look for `dcc-gitex-leads` in the site's Forms dashboard. Submit a test inquiry on the deployed site to verify capture and the `/thanks/` redirect. The local static server can preview both pages and the form steps.
