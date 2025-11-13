---
title: RSVP
menu: Zusagen
template: modular/form
class: rsvp-section
form:
    name: rsvp-form
    action: /thank-you
    fields:
        -
            name: name
            label: 'Dein Name'
            placeholder: 'Vor- und Nachname'
            type: text
            validate:
                required: true
        -
            name: email
            label: 'Deine E-Mail'
            placeholder: name@example.com
            type: email
            validate:
                required: true
        -
            name: zusage
            label: 'Wirst du kommen?'
            type: radio
            options:
                zusage: 'Ja, ich komme'
                absage: 'Nein, leider nicht'
            validate:
                required: true
        -
            name: personen
            label: 'Mit wie vielen Personen kommst du insgesamt?'
            type: number
            min: 1
            max: 10
            validate:
                required: true
                type: int
        -
            name: essen
            label: Essenspräferenz
            type: select
            options:
                normal: Allesesser
                vegetarisch: Vegetarisch
                vegan: Vegan
            validate:
                required: true
        -
            name: allergien
            label: 'Allergien oder Unverträglichkeiten'
            type: textarea
        -
            name: uebernachtung
            label: Übernachtung
            type: radio
            options:
                ja: 'Ich benötige eine Übernachtungsmöglichkeit'
                nein: 'Ich organisiere meine Übernachtung selbst'
            validate:
                required: true
        -
            name: nachricht
            label: 'Nachricht (optional)'
            type: textarea
    buttons:
        -
            type: submit
            value: 'Antwort senden'
    process:
        -
            email:
                from: '{{ form.value.email|default(''no-reply@deine-domain.de'') }}'
                to: felix.gutoehrlein@hotmail.de
                subject: 'Neue RSVP von {{ form.value.name }}'
                body: '{% include ''forms/data.html.twig'' %}'
        -
            save:
                fileprefix: rsvp-
                dateformat: Ymd-His
                extension: txt
                body: '{% include ''forms/data.html.twig'' %}'
        -
            message: 'Danke! Deine Antwort ist bei uns angekommen ♥'
        -
            redirect: /thank-you
---

## Sag uns Bescheid 💌

Bitte gib uns bis **22. August 2026** Bescheid, ob du dabei bist.
