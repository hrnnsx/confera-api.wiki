**Base URL:** `http://localhost:8080`

| Method | Endpoint | Authentication | Request Body | Response |
|---|---|---|---|---|
| POST | `/api/auth/register` | Not Required | `email`, `full_name`, `identity_number`, `institution`, `password`, `confirmed_password` | `message` |
| POST | `/api/auth/login` | Not Required | `email`, `password` | `access_token`, `token_type` |
| GET | `/api/user/me` | Bearer Token | None | `id`, `role`, `full_name`, `identity_number`, `phone`, `institution`, `profile_photo` |
| PATCH | `/api/user/update` | Bearer Token | `phone`, `profile_photo` | `message` |

### Restricted Fields

`id`, `role`, `full_name`, `identity_number`, `institution`, and `email` cannot be updated through the profile update endpoint.

---

## Authentication Notes

- Authentication is managed by Supabase Auth.
- Access tokens are Supabase-issued JWTs.
- Protected endpoints require `Authorization: Bearer <ACCESS_TOKEN>`.
- User identity is extracted from the validated JWT.
- The default role for newly registered users is `participant`.

## Profile Photo Notes

- Storage bucket: `avatars`
- Visibility: Public
- Maximum file size: 5 MB
- Allowed formats: JPEG, PNG, GIF, WebP
- Images are uploaded directly to Supabase Storage.
- The backend stores only the relative image path in `profiles.profile_photo`.