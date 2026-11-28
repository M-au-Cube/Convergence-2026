---
hide:
  - navigation
  - toc
---

# Contact us

A question, a partnership idea, interested in testing our tools or joining the association? Write to us and we will get back to you as soon as possible.

<!--
  Configuration: this form uses Formspree (https://formspree.io/) to send messages from a
  static site. Replace YOUR_FORM_ID here and in docs/fr/nous-contacter.md with your Formspree form ID.
-->
<form class="contact-form" action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
  <div class="contact-form__row">
    <div class="contact-form__field">
      <label for="name">Name *</label>
      <input type="text" id="name" name="name" required autocomplete="name" placeholder="Your name">
    </div>
    <div class="contact-form__field">
      <label for="email">E-mail *</label>
      <input type="email" id="email" name="email" required autocomplete="email" placeholder="your@email.com">
    </div>
  </div>

  <div class="contact-form__row">
    <div class="contact-form__field">
      <label for="status">You are *</label>
      <select id="status" name="status" required>
        <option value="" disabled selected>Select your profile</option>
        <option value="acteur-public">Public sector</option>
        <option value="investisseur">Investor</option>
        <option value="entreprise">Company</option>
        <option value="consommateur">Consumer</option>
        <option value="autre">Other</option>
      </select>
    </div>
    <div class="contact-form__field">
      <label for="organization">Organization</label>
      <input type="text" id="organization" name="organization" autocomplete="organization" placeholder="Optional">
    </div>
  </div>

  <label for="subject">Subject *</label>
  <select id="subject" name="subject" required>
    <option value="" disabled selected>Select a subject</option>
    <option value="information">Request for information</option>
    <option value="outils">Test or use our tools</option>
    <option value="partenariat">Become a partner</option>
    <option value="adhesion">Join the association</option>
    <option value="evenement">Our events</option>
    <option value="autre">Other</option>
  </select>

  <label for="message">Message *</label>
  <textarea id="message" name="message" rows="6" required placeholder="Describe your request…"></textarea>

  <input type="hidden" name="_subject" value="[Convergence] New message">
  <input type="text" name="_gotcha" style="display:none" tabindex="-1" autocomplete="off">

  <button type="submit">Send message</button>
</form>
