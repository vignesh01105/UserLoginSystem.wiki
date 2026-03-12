Client sends username + raw password to your "register" endpoint.
Your server hashes the raw password (never save plaintext) and stores the username and hashed password in the users table.
Later, when the user logs in, the raw password they send is compared to the stored hash (the hash is not reversed).

****Business flow (step‑by‑step for first‑time register + first login)****

****Registration****
* Client -> POST /register { username, password, ... }.
* Server: validate input, call passwordEncoder.encode(password) → hashedPassword.
* Server: save User record { username, password = hashedPassword, roles } in DB.
* Respond 201 OK (or similar).
* First login (authentication)
* Client -> POST /login (or uses Basic) with username + raw password.
* UsernamePasswordAuthenticationFilter (or your controller invoking AuthenticationManager) builds an unauthenticated UsernamePasswordAuthenticationToken(username, rawPassword).
* AuthenticationManager delegates to DaoAuthenticationProvider.
* DaoAuthenticationProvider calls your MyUserDetailsService.loadUserByUsername(username).
* loadUserByUsername fetches the User entity from DB and returns UserDetails including stored hashed password and authorities.
* DaoAuthenticationProvider calls passwordEncoder.matches(rawPassword, storedHashedPassword) (BCrypt in your SecurityConfig).
* If matches → authenticated Authentication returned and SecurityContext is populated → login success (controller can issue JWT).
* If not → authentication fails (401).

****Important implementation notes****

You must hash on register with the same encoder type used to verify (your code uses BCryptPasswordEncoder(12)).
Store only the hash in the DB (never raw password). Also store roles/authorities so Spring can grant access.
SessionCreationPolicy.STATELESS means you won’t keep server sessions—after successful login you normally return a JWT that the client sends on subsequent requests.