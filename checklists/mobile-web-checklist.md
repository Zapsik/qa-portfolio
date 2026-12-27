# Mobile & Web Testing Checklist

A practical checklist I use as a starting point and adapt to each project.

## Functional
- [ ] Core flows work end to end (happy path)
- [ ] Negative scenarios show clear, correct error messages
- [ ] Empty states, loading states, and error states are handled
- [ ] Data entered is saved, displayed, and updated correctly
- [ ] Back / cancel / close actions behave consistently

## Forms & input
- [ ] Required-field validation
- [ ] Invalid formats (email, phone, dates, numbers)
- [ ] Boundary values (min/max length, very long text)
- [ ] Special characters and copy-paste input
- [ ] Keyboard type matches the field (mobile)

## Mobile-specific
- [ ] Works on the agreed device and OS versions
- [ ] Rotation and different screen sizes
- [ ] App behaviour when interrupted (call, notification, backgrounding)
- [ ] Offline / poor network behaviour and recovery
- [ ] Permissions (camera, notifications, location) — granted and denied

## Web-specific
- [ ] Works in the agreed browsers
- [ ] Responsive layout at common breakpoints
- [ ] Links, navigation, and browser Back/Forward
- [ ] Session timeout behaviour

## Regression
- [ ] Previously fixed bugs retested
- [ ] Neighbouring features checked after changes
- [ ] Smoke pass on the release candidate build
