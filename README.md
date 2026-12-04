### Field notes: identity checks at work

Notes from daily use of FaceOnLive in a KYC onboarding flow. Written for myself, shared in case they help someone else.

**What I run**
- Selfie plus ID document, then face match and liveness.
- Passports, national IDs, driver licences and residence permits.
- AML, PEP and sanctions screening in the same onboarding pass.
- API on the backend, SDK in the web and mobile apps.

**What I have noticed**
- Liveness rejects a photo of a photo and a screen replay, which is what I want.
- Glare and cropped document photos cause most of my retries. A clearer capture prompt helps more than tweaking settings.
- Very old documents and poor lighting need extra patience.
- Identical twins are a known weak spot, so those cases go to manual review.

**Habits**
- Keep a human review queue and never skip it.
- Log the reason for every rejection so support can explain it.
- Test with bad photos on purpose.

More on the product: FaceOnLive

[FaceOnLive](https://faceonlive.com/?utm_source=github&utm_medium=profile&utm_campaign=TTVfxcemxsk)