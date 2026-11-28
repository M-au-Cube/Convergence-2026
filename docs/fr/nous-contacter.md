---
hide:
  - navigation
  - toc
---

# Nous contacter

Une question, un projet de partenariat, l'envie de tester nos outils ou de rejoindre l'association ? Écrivez-nous, nous vous répondrons dans les meilleurs délais.

<!--
  Configuration : ce formulaire utilise Formspree (https://formspree.io/) pour l'envoi des
  messages depuis un site statique. Remplacez YOUR_FORM_ID ici et dans docs/en/nous-contacter.md
  par l'identifiant de votre formulaire Formspree.
-->
<form class="contact-form" action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
  <div class="contact-form__row">
    <div class="contact-form__field">
      <label for="name">Nom *</label>
      <input type="text" id="name" name="name" required autocomplete="name" placeholder="Votre nom">
    </div>
    <div class="contact-form__field">
      <label for="email">E-mail *</label>
      <input type="email" id="email" name="email" required autocomplete="email" placeholder="votre@email.com">
    </div>
  </div>

  <div class="contact-form__row">
    <div class="contact-form__field">
      <label for="status">Vous êtes *</label>
      <select id="status" name="status" required>
        <option value="" disabled selected>Sélectionnez votre profil</option>
        <option value="acteur-public">Acteur public</option>
        <option value="investisseur">Investisseur</option>
        <option value="entreprise">Entreprise</option>
        <option value="consommateur">Consommateur</option>
        <option value="autre">Autre</option>
      </select>
    </div>
    <div class="contact-form__field">
      <label for="organization">Organisation</label>
      <input type="text" id="organization" name="organization" autocomplete="organization" placeholder="Facultatif">
    </div>
  </div>

  <label for="subject">Objet *</label>
  <select id="subject" name="subject" required>
    <option value="" disabled selected>Sélectionnez un objet</option>
    <option value="information">Demande d'information</option>
    <option value="outils">Tester ou utiliser nos outils</option>
    <option value="partenariat">Devenir partenaire</option>
    <option value="adhesion">Rejoindre l'association</option>
    <option value="evenement">Nos évènements</option>
    <option value="autre">Autre</option>
  </select>

  <label for="message">Message *</label>
  <textarea id="message" name="message" rows="6" required placeholder="Décrivez votre demande…"></textarea>

  <input type="hidden" name="_subject" value="[Convergence] Nouveau message">
  <input type="text" name="_gotcha" style="display:none" tabindex="-1" autocomplete="off">

  <button type="submit">Envoyer le message</button>
</form>
