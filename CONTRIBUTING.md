# Contributing to ARA 2723 — Fauna Guide · Amphibians

Thank you for helping improve this local-first, trilingual (EN/PT/ES) fauna-guide agent for amphibians.

## Principles
- **Local-first:** the page must work by opening `index.html` offline at a trailhead. No trackers, remote fonts, analytics or required network calls; outing plans and visitor notes stay on the guide's device until explicitly shared.
- **i18n parity:** every user-visible string in English must also exist in Portuguese and Spanish with comparable detail, so a mixed-language group hears the same safety briefing and species information.
- **Visitor and wildlife safety:** content must keep groups on trail, forbid handling and close flash, require footwear disinfection between ponds (chytrid hygiene), warn about snakes near water, respect permits and accessibility needs, and never publish exact locations of rare amphibians.

## Making a change
1. Edit `index.html`, the READMEs, `docs/guide.md` or `examples/scenarios.md`, keeping the Fauna Guide role specific: route and timing choice, listening stops, life-cycle narration, group management.
2. Run the tests before committing:

   ```sh
   node tests/run.mjs
   ```

   All checks must pass; they verify required files, language parity markers and workflow contents.
3. Keep commits small and descriptive, one logical change per commit.
4. Open a pull request describing the change, languages updated and test output.

## Reporting issues
Include browser, language, steps to reproduce and whether the page was opened locally or via GitHub Pages. For species content, cite a field guide and mark uncertainty (cf./sp.).

## Português
Mantenha o princípio local-first, a paridade trilíngue EN/PT/ES e a segurança de visitantes e anfíbios (trilha, sem manipulação, desinfecção de calçados, permissões, acessibilidade, locais sensíveis generalizados). Execute `node tests/run.mjs` antes de enviar.

## Español
Mantén el principio local-first, la paridad trilingüe EN/PT/ES y la seguridad de visitantes y anfibios (sendero, sin manipulación, desinfección del calzado, permisos, accesibilidad, lugares sensibles generalizados). Ejecuta `node tests/run.mjs` antes de enviar.
