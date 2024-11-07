## Translations with Crowdin

This project manages translations with [Crowdin](https://crowdin.com/), a localization platform that provides a translation engine, an editing interface, and GitHub integration.

## How the Setup Works

When changes are made to the English translation files in `src/i18n/resources/en` (excluding the `panEuropean` folder) on the `development` branch, a [workflow](https://github.com/openforis/fra-platform/blob/development/.github/workflows/translations-upload-workflow.yml) automatically uploads these files to our Crowdin project. This process uses the GitHub secrets `CROWDIN_PROJECT_ID` and `CROWDIN_PERSONAL_TOKEN`.

Once the updated files are in Crowdin, you can either initiate a translation job or manually translate content through Crowdin’s editor.

The "[New Crowdin Translations PR](https://github.com/openforis/fra-platform/actions/workflows/translations-download-workflow.yml)" workflow will then open a pull request with the latest **approved** translations from Crowdin.

## Adding New Translations

1. Add the English source text to the appropriate file. Once committed to the `development` branch, the text will sync automatically with Crowdin.

2. Log in to [Crowdin.com](https://crowdin.com/) using the credentials provided by the development team.

In the project dashboard, you will see the translation status for each language. Non-approved translations are highlighted in blue in the progress bars. The percentages indicate the total translated texts and the share that are approved.



https://github.com/user-attachments/assets/54199c32-767d-4ca0-9766-3534a16925d1




3. Run the Pre-translation job from the project dashboard. Select the target languages and source files for pre-translation.

   **Important**: Check the option "Apply for untranslated strings only" to prevent overwriting existing translations.


https://github.com/user-attachments/assets/3a37b705-a2ad-4b2e-a057-b39c6a0979bd


Once the job completes, the new translations will have a status of "Not Approved". To make them available for export, they need to be manually approved.

4. Review and approve the new translations for each language as needed.


https://github.com/user-attachments/assets/45c1e10a-bb87-476d-bc9a-b3340b1e070c



Sometimes, the Pre-translation job may not translate all strings. In such cases, manual translation is required. As an example, in the following case, certain new strings in Chinese remained untranslated after running the job:


https://github.com/user-attachments/assets/ff513aee-f258-45cc-ba4b-ed52d088535f




5. Manually add missing translations:

- Open the language editor for the file with missing translations.
- Filter the strings by "Untranslated".
- Add the translations, save, and then change the filter to "Not Approved."
- Approve the translations.

    Example for Spanish:

https://github.com/user-attachments/assets/f11a11b6-12ea-45e2-ac4c-d9483e4a75af


6. Open a PR by using the "[New Crowdin Translations PR](https://github.com/openforis/fra-platform/actions/workflows/translations-download-workflow.yml)" workflow.

https://github.com/user-attachments/assets/7c570ed0-515d-4a45-ad51-b724e5b092ea

An example of a resulting PR can be found [here](https://github.com/openforis/fra-platform/pull/4088).

If any changes are requested for the translations, you can update them in Crowdin (like in the previous step, only now replacing the text), and then re-run the workflow. This will update the PR branch with a new commit.



