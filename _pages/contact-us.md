---
title: "Contact EcommerceMart: We're Here to Help You Succeed Online"
description: "Get in touch with EcommerceMart for inquiries, support, collaborations, or feedback. We’re always happy to hear from you. You can also send an email at"
layout: archive
permalink: "/contact-us"
image: /assets/images/Contact-us-for-support-on-GitHub-and-ecommerce-development-inquiries.webp
---

<div class="form-box">
  <div class="contact-head">
    {% if site.contact.description %}
    <p class="page-description">{{site.contact.description}} <a href="mailto:CodingRhodes@gmail.com">CodingRhodes@gmail.com</a>.</p>
    
    {% endif %}
  </div>
  <form class="form" id="contact-form" data-script-url="{{ site.contact_script_url }}" data-contact-email="{{ site.author.email | default: 'CodingRhodes@gmail.com' }}">
    <input type="hidden" name="site" value="{{ site.title }}">
    <input type="text" name="_gotcha" style="display:none" tabindex="-1" autocomplete="off">
    <div class="form__group">
      <label class="form__label screen-reader-text" for="form-name">Your Name</label>
      <input class="form__input" id="form-name" type="text" name="name" placeholder="Name..." required>
    </div>
    <div class="form__group">
      <label class="form__label screen-reader-text" for="form-email">Your Email</label>
      <input class="form__input" id="form-email" type="email" name="_replyto" placeholder="Email..." required>
    </div>
    <div class="form__group">
      <label class="form__label screen-reader-text" for="form-text">Your Message</label>
      <textarea class="form__input" id="form-text" name="message" rows="10" placeholder="Message..." required></textarea>
    </div>
    <div class="form__group">
      <button class="button" type="submit" id="contact-submit">Send Message</button>
    </div>
    <div id="contact-status" role="status" aria-live="polite"></div>
    <bR>
    <br>
    <p class="mb-4">We strive to respond within 24-48 hours during business days. We appreciate your interest and look forward to assisting you!</p>

  </form>
</div>
<script src="{{ site.baseurl }}/assets/js/contact-form.js" defer></script>
