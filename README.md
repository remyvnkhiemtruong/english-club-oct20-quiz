# English Club — Vietnamese Women's Day (October 20) Quiz

Interactive solo and live multiplayer quiz game built with **Next.js** and **Neon PostgreSQL** for the **Vo Van Kiet High School English Club** celebration of Vietnamese Women's Day (October 20).

- **Repository:** https://github.com/remyvnkhiemtruong/english-club-oct20-quiz
- **Live Site:** https://2010-beta-two.vercel.app
- **Tech Stack:** Next.js, TypeScript, Tailwind CSS, PostgreSQL (Neon), Vercel
- **Author:** Truong Minh Khiem (`RemyVN`) · Question Bank by Mrs. Phan Thanh Thuy (Vo Van Kiet High School)

---

## Features & Game Rules

- **Teacher-Curated Question Bank:** Uses exclusively the **12 questions** supplied by Mrs. Phan Thanh Thuy (Vietnamese Women's Day history, ten women at Đồng Lộc Junction, Lý Chiêu Hoàng, Trưng Trắc, Công–Dung–Ngôn–Hạnh, two original illustrated questions cropped directly from the teacher's document, riddle, 'eight golden words', Nguyễn Thị Định, Đặng Thùy Trâm, and October 20 significance).
- **Solo & Live Quiz Modes:**
  - **12 unique questions** per session with **30 seconds per question** (client solo timer & synchronized server clock in Live rooms).
  - **Live Host (`/live/host`):** Auto-generates room code and QR for up to 50 students; MC controls Start, Reveal, and Next.
  - **Projector View (`/live/screen/CODE`):** Displays current question, response count (`X/Y`), and live leaderboard.
- **Scoring:** 100 base points per correct answer, up to 50 speed points, and a 20-point streak bonus for 3+ consecutive correct answers (server-validated, counted once per answer).
- **Synthesized Background Music:** Built-in Web Audio picker featuring 3 original royalty-free tracks (*Gentle Bloom*, *Heartfelt Thanks*, *Joyful October*) with independent volume control and zero external audio dependencies.

---

## Getting Started

```bash
git clone https://github.com/remyvnkhiemtruong/english-club-oct20-quiz.git
cd english-club-oct20-quiz
npm install
cp .env.example .env
npm run dev
```

Apply database schema from `db/live-quiz.sql` to your Neon PostgreSQL instance before hosting Live Quiz rooms.

---

## Verification & Build

```bash
npm run build
```

`npm run build` automatically runs `scripts/check-quiz-bank.mjs` (verifying all 12 teacher answers, WebP image integrity via RIFF/SHA-256, and 100 non-repeating random rounds) and server scoring tests before compiling Next.js.

---

## Credits & License

- **Question Content:** Mrs. Phan Thanh Thuy — English Teacher, Vo Van Kiet High School.
- **System Development:** Truong Minh Khiem (`RemyVN`), Faculty of Information Technology, HCMUE.
