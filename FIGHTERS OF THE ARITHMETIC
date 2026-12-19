"""
FIGHTERS OF THE ARITHMETIC — Standalone Python / Tkinter Edition
================================================================
Single-file, zero-dependency port of the adaptive dungeon arcade game.
Includes:
  - Dungeon title screen with clickable rusty "O" door, cracks & falling nuts
  - ~5-second first-person tunnel-rush transit animation
  - 5 distinct fighters (Ninja, Wizard, Tantric, Samurai, Boxer) + 5-streak Specials
  - Shifting castle guards (Pikeman, Shieldbearer, Archer) & Iron Gatekeeper boss
  - Adaptive +, -, ×, ÷ engine (zero remainders, no division by zero, no negatives)
  - Calm Mode relief (3 misses steps down tier, reduces carries/borrows, adds +6s)
  - Optional 3-second Blitz toggle, Stats window, and local JSON persistence

Run:
    python fighters_of_the_arithmetic.py
    python fighters_of_the_arithmetic.py --test
"""

from __future__ import annotations

import json
import math
import random
import sys
import time
import tkinter as tk
from dataclasses import asdict, dataclass, field
from pathlib import Path
from tkinter import messagebox
from typing import Dict, List, Optional, Tuple

SAVE_PATH = Path("fighters_save.json")
OPS = ("+", "-", "×", "÷")


# ============================================================================
# 1. FIGHTER ROSTER & LEVEL CONFIG (mirrors src/game/progression.ts)
# ============================================================================

@dataclass(frozen=True)
class Fighter:
    id: str
    name: str
    weapon: str
    special_name: str
    primary: str
    accent: str
    bonus: str  # double_strike | arcane_shield | calm_heal | armor_break | stun_uppercut


FIGHTERS: List[Fighter] = [
    Fighter("ninja", "Ninja", "Shurikens", "Shadow Flurry", "#4f46e5", "#38bdf8", "double_strike"),
    Fighter("wizard", "Wizard", "Spells", "Prismatic Nova", "#9333ea", "#facc15", "arcane_shield"),
    Fighter("tantric", "Tantric", "Mantras", "Resonance Mandala", "#ea580c", "#fbbf24", "calm_heal"),
    Fighter("samurai", "Samurai", "Katana", "Iaijutsu Flash", "#dc2626", "#fda4af", "armor_break"),
    Fighter("boxer", "Boxer", "Gloves", "Uppercut Comet", "#16a34a", "#ef4444", "stun_uppercut"),
]
FIGHTER_MAP: Dict[str, Fighter] = {f.id: f for f in FIGHTERS}

BOSS_NAMES = [
    "Iron Gatekeeper", "Rusted Warden", "Bell-Tower Sentinel", "Cinder Bastion",
    "Obsidian Bailiff", "Brass Colossus", "Vault Breaker", "Ash Knight",
    "Foundry Regent", "Grand Arithmancer",
]


@dataclass
class LevelConfig:
    level: int
    is_boss: bool
    boss_name: Optional[str]
    base_tier: float
    enemy_roster: List[str]
    unlock_threshold: float
    problem_count: int
    enemy_max_hp: int


def get_level_config(level: int, problem_count: int = 10) -> LevelConfig:
    lvl = max(1, min(100, int(level)))
    is_boss = lvl % 10 == 0
    base_tier = round(max(1.0, min(10.0, 1.0 + ((lvl - 1) / 99.0) * 9.0)), 1)
    guards = ["pikeman", "shieldbearer", "archer"]
    roster = ["iron_gatekeeper"] if is_boss else [
        guards[(lvl - 1) % 3], guards[lvl % 3], guards[(lvl + 1) % 3]
    ]
    return LevelConfig(
        level=lvl,
        is_boss=is_boss,
        boss_name=BOSS_NAMES[lvl // 10 - 1] if is_boss else None,
        base_tier=base_tier,
        enemy_roster=roster,
        unlock_threshold=0.65 if is_boss else 0.60,
        problem_count=problem_count,
        enemy_max_hp=problem_count * (14 if is_boss else 10),
    )


# ============================================================================
# 2. ADAPTIVE MATH ENGINE & INVARIANT TESTS (mirrors src/game/math_engine.ts)
# ============================================================================

@dataclass
class Problem:
    a: int
    b: int
    op: str
    answer: int
    prompt: str
    tier: float
    has_carry_or_borrow: bool
    calm_hint: str


def has_carry(a: int, b: int) -> bool:
    x, y = abs(a), abs(b)
    while x > 0 or y > 0:
        if (x % 10) + (y % 10) >= 10:
            return True
        x //= 10
        y //= 10
    return False


def has_borrow(a: int, b: int) -> bool:
    x, y = abs(a), abs(b)
    while x > 0 or y > 0:
        if (x % 10) < (y % 10):
            return True
        x //= 10
        y //= 10
    return False


def generate_problem(tier: float, calm_ease: bool = False, prev_prompt: str = "", rng=random) -> Problem:
    tier = max(1.0, min(10.0, round(tier, 1)))
    avoid_cb = calm_ease or tier <= 2.5

    for _ in range(6):
        op = rng.choice(OPS)
        if op == "+":
            max_v = round(8 + tier * 9.2)
            if avoid_cb:
                a_t = rng.randint(1, min(8, max_v // 12 + 1)) if tier >= 2.2 else 0
                b_t = rng.randint(1, max(1, 9 - a_t)) if tier >= 3.0 else 0
                a_o = rng.randint(1, 7)
                b_o = rng.randint(1, max(1, 9 - a_o))
                a, b = a_t * 10 + a_o, b_t * 10 + b_o
            else:
                lo = 1 if tier <= 2 else round(tier * 2.2)
                a = rng.randint(lo, max(lo + 3, int(max_v * 0.72)))
                b = rng.randint(lo, max(lo + 3, int(max_v * 0.62)))
            prob = Problem(a, b, "+", a + b, f"{a} + {b}", tier, has_carry(a, b),
                           f"Add ones ({a % 10} + {b % 10}), then add tens.")
        elif op == "-":
            max_a = round(12 + tier * 9.8)
            if avoid_cb:
                a_t = rng.randint(2, min(9, max_a // 11 + 1)) if tier >= 2.2 else 1
                b_t = rng.randint(0, a_t - 1) if a_t > 1 else 0
                a_o = rng.randint(2, 9)
                b_o = rng.randint(1, a_o)
                a, b = a_t * 10 + a_o, b_t * 10 + b_o
                if a == b:
                    a += 2
            else:
                a = rng.randint(max(4, round(tier * 4)), max_a)
                b = rng.randint(1, max(2, a - 1))
                if a < b:
                    a, b = b, a
            prob = Problem(a, b, "-", a - b, f"{a} - {b}", tier, has_borrow(a, b),
                           f"Count up calmly from {b} to {a}.")
        elif op == "×":
            if calm_ease or tier <= 2.4:
                a = rng.choice([2, 3, 4, 5, 10])
                b = rng.randint(2, 5 if tier <= 1.6 else 7)
            elif tier <= 5.5:
                a = rng.randint(2, min(9, round(4 + tier * 0.85)))
                b = rng.randint(2, min(10, round(4 + tier)))
            else:
                a = rng.randint(3, min(12, round(6 + tier * 0.6)))
                b = rng.randint(4, min(12, round(7 + tier * 0.5)))
            prob = Problem(a, b, "×", a * b, f"{a} × {b}", tier, False,
                           f"Think of {a} equal groups of {b}.")
        else:
            # Construct dividend = divisor * quotient -> GUARANTEES zero remainder & no /0
            if calm_ease or tier <= 2.6:
                d = rng.choice([2, 3, 4, 5])
                q = rng.randint(2, 5 if tier <= 1.8 else 7)
            elif tier <= 6.0:
                d = rng.randint(2, min(9, round(4 + tier * 0.7)))
                q = rng.randint(2, min(10, round(5 + tier * 0.75)))
            else:
                d = rng.randint(3, min(12, round(6 + tier * 0.55)))
                q = rng.randint(3, min(12, round(7 + tier * 0.5)))
            dividend = d * q
            prob = Problem(dividend, d, "÷", q, f"{dividend} ÷ {d}", tier, False,
                           f"Flip it: {d} × ? = {dividend}.")
        if prob.prompt != prev_prompt:
            return prob
    return prob


def time_limit_for(op: str, tier: float, calm_ease: bool, blitz: bool) -> float:
    if blitz:
        return 3.0
    base = {"+": 15.0, "-": 16.0, "×": 18.0, "÷": 19.0}[op]
    return base + (2.0 if tier <= 3 else 1.0 if tier <= 6 else 0.0) + (6.0 if calm_ease else 0.0)


def run_math_tests(samples_per_tier: int = 120) -> Tuple[bool, str]:
    rng = random.Random(20260419)
    checks = 0
    for tier in range(1, 11):
        for i in range(samples_per_tier):
            calm = i % 5 == 0
            p = generate_problem(float(tier), calm_ease=calm, rng=rng)
            checks += 1
            assert isinstance(p.answer, int), f"Non-integer answer: {p}"
            if p.op == "+":
                assert p.a + p.b == p.answer
                if calm or tier <= 2.5:
                    assert not has_carry(p.a, p.b), f"Unexpected carry: {p}"
            elif p.op == "-":
                assert p.a - p.b == p.answer and p.answer >= 0
                if calm or tier <= 2.5:
                    assert not has_borrow(p.a, p.b), f"Unexpected borrow: {p}"
            elif p.op == "×":
                assert p.a * p.b == p.answer and p.answer <= 144
            elif p.op == "÷":
                assert p.b != 0 and p.a % p.b == 0 and p.a // p.b == p.answer
    return True, f"All {checks} invariant checks passed across tiers 1-10."


# ============================================================================
# 3. PERSISTENCE ADAPTER (local JSON file)
# ============================================================================

@dataclass
class PlayerProgress:
    equipped_fighter: str = "ninja"
    levels_played: int = 0
    highest_unlocked_level: int = 1
    correct_count: int = 0
    wrong_count: int = 0
    difficulty_tier: float = 1.0
    boss_clears: int = 0
    best_streak: int = 0
    blitz_mode: bool = False
    problems_per_level: int = 10
    op_accuracy: Dict[str, Dict[str, int]] = field(
        default_factory=lambda: {op: {"correct": 0, "wrong": 0} for op in OPS}
    )
    level_records: Dict[str, Dict[str, int]] = field(default_factory=dict)
    calm_log: List[str] = field(default_factory=list)


def load_progress() -> PlayerProgress:
    try:
        if SAVE_PATH.exists():
            raw = json.loads(SAVE_PATH.read_text(encoding="utf-8"))
            p = PlayerProgress(**{k: v for k, v in raw.items() if k in PlayerProgress.__dataclass_fields__})
            return p
    except Exception:
        pass
    return PlayerProgress()


def save_progress(p: PlayerProgress) -> None:
    try:
        SAVE_PATH.write_text(json.dumps(asdict(p), indent=2), encoding="utf-8")
    except Exception:
        pass


# ============================================================================
# 4. TKINTER 60FPS-STYLE GAME APPLICATION
# ============================================================================

class ArithmeticGameApp:
    def __init__(self, root: tk.Tk) -> None:
        self.root = root
        self.root.title("Fighters of the Arithmetic")
        self.root.geometry("1040x680")
        self.root.minsize(820, 560)
        self.root.configure(bg="#0e0c0b")

        self.progress = load_progress()
        self.screen = "TITLE"
        self.selected_level = 1
        self.crack_stage = 0
        self.nuts: List[Dict[str, float]] = []
        self.particles: List[Dict[str, float]] = []
        self.floating: List[Dict[str, object]] = []
        self.tunnel_t = 0.0
        self.last_tick = time.perf_counter()

        # Combat state
        self.cfg: Optional[LevelConfig] = None
        self.problem: Optional[Problem] = None
        self.q_index = 0
        self.player_hp = 100
        self.enemy_hp = 100
        self.tier = 1.0
        self.c_streak = 0
        self.w_streak = 0
        self.best_lvl_streak = 0
        self.calm_turns = 0
        self.lvl_correct = 0
        self.lvl_wrong = 0
        self.shield = False
        self.stunned = False
        self.time_left = 15.0
        self.time_limit = 15.0
        self.player_lunge = 0.0
        self.enemy_lunge = 0.0
        self.calm_note = ""
        self.locked = False

        # Main Canvas
        self.canvas = tk.Canvas(root, bg="#0e0c0b", highlightthickness=0)
        self.canvas.pack(fill="both", expand=True)
        self.canvas.bind("<Button-1>", self._on_canvas_click)
        self.canvas.bind("<Motion>", self._on_canvas_motion)

        # HUD frame overlay (shown only during combat)
        self.hud_frame = tk.Frame(root, bg="#14100d", bd=1, relief="solid")
        self.prompt_lbl = tk.Label(self.hud_frame, text="", font=("Courier", 24, "bold"),
                                   fg="#fff3e6", bg="#14100d", width=13)
        self.prompt_lbl.pack(side="left", padx=14, pady=10)
        self.entry = tk.Entry(self.hud_frame, font=("Courier", 22, "bold"), width=7,
                              bg="#0c0908", fg="#fff3e6", insertbackground="#e08a34", justify="center")
        self.entry.pack(side="left", padx=8, pady=10)
        self.entry.bind("<Return>", lambda _e: self.submit_answer())
        tk.Button(self.hud_frame, text="Strike", command=self.submit_answer,
                  bg="#b83d24", fg="#fff8f2", font=("Helvetica", 12, "bold"),
                  padx=18, pady=8, relief="flat").pack(side="left", padx=8)
        self.blitz_btn = tk.Button(self.hud_frame, text="Calm Timer", command=self.toggle_blitz,
                                   bg="#241b16", fg="#f2eae0", font=("Helvetica", 10, "bold"),
                                   padx=10, pady=8, relief="flat")
        self.blitz_btn.pack(side="left", padx=6)
        tk.Button(self.hud_frame, text="Title", command=self.go_title,
                  bg="#241b16", fg="#d8c4b0", font=("Helvetica", 10),
                  padx=10, pady=8, relief="flat").pack(side="left", padx=6)

        # Bottom title toolbar
        self.title_bar = tk.Frame(root, bg="#120d0a", pady=8)
        self._build_title_bar()
        self.title_bar.pack(side="bottom", fill="x")

        self.door_bbox = (0, 0, 0, 0)
        self.elapsed = 0.0
        self._loop()

    def _build_title_bar(self) -> None:
        tk.Label(self.title_bar, text="Fighter:", bg="#120d0a", fg="#bfa994",
                 font=("Helvetica", 10)).pack(side="left", padx=(14, 4))
        self.fighter_var = tk.StringVar(value=self.progress.equipped_fighter)
        for f in FIGHTERS:
            tk.Radiobutton(
                self.title_bar, text=f.name, value=f.id, variable=self.fighter_var,
                command=self._on_pick_fighter, bg="#120d0a", fg="#f2eae0",
                selectcolor="#2b1e16", activebackground="#1e1612", font=("Helvetica", 9, "bold")
            ).pack(side="left", padx=4)

        tk.Button(self.title_bar, text="Stats", command=self.show_stats,
                  bg="#241b16", fg="#f2eae0", relief="flat", padx=12, pady=5).pack(side="right", padx=8)
        tk.Button(self.title_bar, text="Boss Gate (10)", command=lambda: self.start_tunnel(10),
                  bg="#521e13", fg="#fde68a", relief="flat", padx=12, pady=5).pack(side="right", padx=6)
        tk.Button(self.title_bar, text="Enter Floor 1", command=lambda: self.start_tunnel(self.selected_level),
                  bg="#b83d24", fg="#fff8f2", font=("Helvetica", 10, "bold"),
                  relief="flat", padx=16, pady=5).pack(side="right", padx=6)

    def _on_pick_fighter(self) -> None:
        self.progress.equipped_fighter = self.fighter_var.get()
        save_progress(self.progress)

    def _spawn_nuts(self, count: int) -> None:
        x0, y0, x1, y1 = self.door_bbox
        if x1 <= x0:
            return
        for _ in range(count):
            self.nuts.append({
                "x": random.uniform(x0 + 10, x1 - 10),
                "y": random.uniform(y0 + 10, y1 - 10),
                "vx": random.uniform(-45, 45),
                "vy": random.uniform(-70, -15),
                "s": random.choice([4, 6]),
            })

    def _on_canvas_motion(self, event: tk.Event) -> None:
        if self.screen != "TITLE":
            return
        x0, y0, x1, y1 = self.door_bbox
        if x0 <= event.x <= x1 and y0 <= event.y <= y1:
            if self.crack_stage < 2:
                self.crack_stage += 1
                self._spawn_nuts(3)

    def _on_canvas_click(self, event: tk.Event) -> None:
        if self.screen != "TITLE":
            return
        x0, y0, x1, y1 = self.door_bbox
        if x0 <= event.x <= x1 and y0 <= event.y <= y1:
            self.crack_stage = 3
            self._spawn_nuts(8)
            self.root.after(220, lambda: self.start_tunnel(self.selected_level))

    def start_tunnel(self, level: int) -> None:
        self.selected_level = level
        self.screen = "TUNNEL"
        self.tunnel_t = 0.0
        self.particles.clear()
        self.title_bar.pack_forget()
        self.hud_frame.place_forget()

    def start_combat(self, level: int) -> None:
        self.cfg = get_level_config(level, self.progress.problems_per_level)
        self.q_index = 0
        self.player_hp = 100
        self.enemy_hp = self.cfg.enemy_max_hp
        self.tier = self.cfg.base_tier if level > 1 else min(2.5, max(1.0, self.progress.difficulty_tier))
        self.c_streak = 0
        self.w_streak = 0
        self.best_lvl_streak = 0
        self.calm_turns = 0
        self.lvl_correct = 0
        self.lvl_wrong = 0
        self.shield = False
        self.stunned = False
        self.calm_note = ""
        self.screen = "COMBAT"
        self.hud_frame.place(relx=0.5, rely=0.92, anchor="center")
        self._next_question()

    def _next_question(self) -> None:
        assert self.cfg is not None
        prev = self.problem.prompt if self.problem else ""
        self.problem = generate_problem(self.tier, calm_ease=(self.calm_turns > 0), prev_prompt=prev)
        self.time_limit = time_limit_for(self.problem.op, self.tier, self.calm_turns > 0, self.progress.blitz_mode)
        self.time_left = self.time_limit
        self.locked = False
        self.prompt_lbl.config(text=f"{self.problem.prompt} = ?")
        self.entry.delete(0, "end")
        self.entry.focus_set()

    def toggle_blitz(self) -> None:
        self.progress.blitz_mode = not self.progress.blitz_mode
        self.blitz_btn.config(text="3s Blitz" if self.progress.blitz_mode else "Calm Timer",
                              bg="#6b3410" if self.progress.blitz_mode else "#241b16")
        if self.problem:
            self.time_limit = time_limit_for(self.problem.op, self.tier, self.calm_turns > 0, self.progress.blitz_mode)
            self.time_left = min(self.time_left, self.time_limit)
        save_progress(self.progress)

    def submit_answer(self, timeout: bool = False) -> None:
        if self.screen != "COMBAT" or self.locked or not self.problem or not self.cfg:
            return
        self.locked = True
        raw = self.entry.get().strip()
        is_right = (not timeout) and raw.isdigit() and int(raw) == self.problem.answer
        fighter = FIGHTER_MAP[self.progress.equipped_fighter]
        w = self.canvas.winfo_width()
        h = self.canvas.winfo_height()

        op_stat = self.progress.op_accuracy[self.problem.op]
        if is_right:
            op_stat["correct"] += 1
            self.progress.correct_count += 1
            self.lvl_correct += 1
            self.c_streak += 1
            self.w_streak = 0
            self.best_lvl_streak = max(self.best_lvl_streak, self.c_streak)
            self.progress.best_streak = max(self.progress.best_streak, self.c_streak)
            self.calm_turns = max(0, self.calm_turns - 1)

            special = self.c_streak % 5 == 0
            dmg = 14 if self.cfg.is_boss else 11
            if special:
                if fighter.bonus == "double_strike":
                    dmg *= 2
                elif fighter.bonus == "armor_break":
                    dmg = int(dmg * 1.75)
                elif fighter.bonus == "arcane_shield":
                    dmg = int(dmg * 1.35)
                    self.shield = True
                elif fighter.bonus == "calm_heal":
                    dmg = int(dmg * 1.2)
                    self.player_hp = min(100, self.player_hp + 25)
                elif fighter.bonus == "stun_uppercut":
                    dmg = int(dmg * 1.35)
                    self.stunned = True
                self.calm_note = f"{fighter.special_name} unleashed!"
            if self.c_streak % 3 == 0 and self.tier < 10.0:
                self.tier = min(10.0, round(self.tier + 0.5, 1))
                if not special:
                    self.calm_note = f"3 in a row! Tier gently stepped up to {self.tier:.1f}."

            self.enemy_hp = max(0, self.enemy_hp - dmg)
            self.player_lunge = 1.0
            self._burst(w * 0.75, h * 0.58, "#fde047" if special else fighter.accent, 22 if special else 12)
            self.floating.append({"x": w * 0.75, "y": h * 0.42, "t": 1.0,
                                  "txt": f"{fighter.special_name}! -{dmg}" if special else f"-{dmg}",
                                  "color": "#fde047" if special else fighter.accent})
        else:
            op_stat["wrong"] += 1
            self.progress.wrong_count += 1
            self.lvl_wrong += 1
            self.c_streak = 0
            self.w_streak += 1
            if self.w_streak >= 3:
                old = self.tier
                self.tier = max(1.0, round(self.tier - 0.8, 1))
                self.w_streak = 0
                self.calm_turns = 3
                msg = f"Tier {old:.1f} → {self.tier:.1f}: softened numbers & +6s breath timer."
                self.calm_note = f"Calm Mode: {msg}"
                self.progress.calm_log.insert(0, msg)
                self.progress.calm_log = self.progress.calm_log[:6]

            strike = 18 if self.cfg.is_boss else 13
            if self.calm_turns > 0:
                strike = max(6, round(strike * 0.6))
            if self.shield:
                self.shield = False
                self.floating.append({"x": w * 0.25, "y": h * 0.42, "t": 1.0, "txt": "SHIELDED", "color": "#fde047"})
            elif self.stunned:
                self.stunned = False
                self.floating.append({"x": w * 0.25, "y": h * 0.42, "t": 1.0, "txt": "STUNNED", "color": "#fde047"})
            else:
                self.player_hp = max(0, self.player_hp - strike)
                self.enemy_lunge = 1.0
                self._burst(w * 0.25, h * 0.58, "#f87171", 12)
                self.floating.append({"x": w * 0.25, "y": h * 0.42, "t": 1.0,
                                      "txt": f"-{strike} (ans {self.problem.answer})", "color": "#fca5a5"})

        self.progress.difficulty_tier = self.tier
        save_progress(self.progress)

        self.q_index += 1
        ended = self.q_index >= self.cfg.problem_count or self.player_hp <= 0 or self.enemy_hp <= 0
        self.root.after(680 if is_right else 920, self._finish_level if ended else self._next_question)

    def _finish_level(self) -> None:
        assert self.cfg is not None
        total = max(1, self.lvl_correct + self.lvl_wrong)
        acc = round((self.lvl_correct / total) * 100)
        cleared = (self.lvl_correct / total) >= self.cfg.unlock_threshold and self.player_hp > 0
        self.progress.levels_played += 1
        if cleared:
            self.progress.highest_unlocked_level = min(100, max(self.progress.highest_unlocked_level, self.cfg.level + 1))
            if self.cfg.is_boss:
                self.progress.boss_clears += 1
        rec = self.progress.level_records.get(str(self.cfg.level), {"attempts": 0, "clears": 0, "best": 0})
        rec["attempts"] += 1
        rec["clears"] += 1 if cleared else 0
        rec["best"] = max(rec["best"], acc)
        self.progress.level_records[str(self.cfg.level)] = rec
        save_progress(self.progress)

        msg = (f"Accuracy: {acc}% (need {int(self.cfg.unlock_threshold * 100)}%)\n"
               f"Right: {self.lvl_correct}  |  Missed: {self.lvl_wrong}\n"
               f"Current Tier: {self.tier:.1f}")
        if cleared:
            messagebox.showinfo("Floor Cleared!" if not self.cfg.is_boss else "Boss Gate Broken!", msg)
            if self.cfg.level < 100 and messagebox.askyesno("Continue", f"Enter Floor {self.cfg.level + 1}?"):
                self.start_tunnel(self.cfg.level + 1)
                return
        else:
            messagebox.showinfo("Regroup & Breathe", msg)
        self.go_title()

    def go_title(self) -> None:
        self.screen = "TITLE"
        self.hud_frame.place_forget()
        self.title_bar.pack(side="bottom", fill="x")

    def show_stats(self) -> None:
        p = self.progress
        lines = [
            f"Equipped Fighter: {FIGHTER_MAP[p.equipped_fighter].name}",
            f"Levels Played: {p.levels_played}   |   Boss Clears: {p.boss_clears}",
            f"Correct / Wrong: {p.correct_count} / {p.wrong_count}",
            f"Difficulty Tier: {p.difficulty_tier:.1f}   |   Best Streak: {p.best_streak}",
            "",
            "Per-Operation Accuracy:",
        ]
        for op in OPS:
            c, w = p.op_accuracy[op]["correct"], p.op_accuracy[op]["wrong"]
            pct = f"{round((c / (c + w)) * 100)}%" if (c + w) > 0 else "—"
            lines.append(f"  {op} : {pct}  ({c} right, {w} missed)")
        if p.calm_log:
            lines.append("\nRecent Calm Mode Adaptations:")
            lines.extend(f"  • {item}" for item in p.calm_log[:3])
        messagebox.showinfo("Progress & Calm Check", "\n".join(lines))

    def _burst(self, x: float, y: float, color: str, count: int) -> None:
        for _ in range(count):
            a = random.uniform(0, math.tau)
            s = random.uniform(60, 240)
            self.particles.append({"x": x, "y": y, "vx": math.cos(a) * s, "vy": math.sin(a) * s - 40,
                                   "life": 0.6, "c": color})

    def _loop(self) -> None:
        now = time.perf_counter()
        dt = min(0.05, max(0.001, now - self.last_tick))
        self.last_tick = now
        self.elapsed += dt

        self.canvas.delete("all")
        w = max(320, self.canvas.winfo_width())
        h = max(240, self.canvas.winfo_height())

        if self.screen == "TITLE":
            self._render_title(w, h, dt)
        elif self.screen == "TUNNEL":
            self._render_tunnel(w, h, dt)
        else:
            if not self.locked and self.problem:
                self.time_left = max(0.0, self.time_left - dt)
                if self.time_left <= 0:
                    self.submit_answer(timeout=True)
            self._render_combat(w, h, dt)

        self.root.after(16, self._loop)

    def _render_title(self, w: int, h: int, dt: float) -> None:
        # Subterranean dungeon cave background archways
        self.canvas.create_rectangle(0, 0, w, h, fill="#110d0b", outline="")
        for i in range(5):
            pad = i * 48
            self.canvas.create_arc(pad, pad - 60, w - pad, h * 1.4, start=0, extent=180,
                                   style="arc", outline="#2d221b", width=16)
        # Warm wall torch glow
        for tx in (w * 0.14, w * 0.86):
            r = 72 + math.sin(self.elapsed * 5 + tx) * 8
            self.canvas.create_oval(tx - r, h * 0.42 - r, tx + r, h * 0.42 + r, fill="#381d0f", outline="")
            self.canvas.create_oval(tx - 10, h * 0.42 - 18, tx + 10, h * 0.42 + 6, fill="#f59e0b", outline="")

        # Forged red-to-brown title
        self.canvas.create_text(w / 2, h * 0.27, text="FIGHTERS", fill="#cf3421",
                                font=("Georgia", int(w * 0.075), "bold"))
        door_r = max(36, int(w * 0.044))
        dx, dy = w * 0.36, h * 0.48
        self.door_bbox = (dx - door_r, dy - door_r, dx + door_r, dy + door_r)

        # Rusty iron "O" tunnel door
        self.canvas.create_oval(dx - door_r, dy - door_r, dx + door_r, dy + door_r,
                                fill="#7a3418", outline="#b85a2b", width=7)
        self.canvas.create_line(dx - door_r + 8, dy - 10, dx + door_r - 8, dy - 10, fill="#34180c", width=5)
        self.canvas.create_line(dx - door_r + 8, dy + 14, dx + door_r - 8, dy + 14, fill="#34180c", width=5)
        self.canvas.create_oval(dx + door_r * 0.35, dy - 9, dx + door_r * 0.68, dy + 11, outline="#e09a58", width=3)
        if self.crack_stage >= 1:
            self.canvas.create_line(dx - 16, dy - 26, dx - 6, dy, dx - 18, dy + 24, fill="#1a0b05", width=3)
        if self.crack_stage >= 2:
            self.canvas.create_line(dx + 10, dy - 22, dx + 2, dy + 4, dx + 14, dy + 26, fill="#1a0b05", width=3)

        self.canvas.create_text(dx + door_r + 28, dy, text="F   THE", fill="#9f3119",
                                font=("Georgia", int(w * 0.072), "bold"), anchor="w")
        self.canvas.create_text(w / 2, h * 0.69, text="ARITHMETIC", fill="#732813",
                                font=("Georgia", int(w * 0.068), "bold"))
        self.canvas.create_text(w / 2, h * 0.82, text="Click the rusty O door to rush through the dungeon tunnel",
                                fill="#cbb8a3", font=("Helvetica", 12))

        # Falling nuts physics
        alive = []
        for n in self.nuts:
            n["vy"] += 260 * dt
            n["x"] += n["vx"] * dt
            n["y"] += n["vy"] * dt
            if n["y"] < h + 20:
                s = n["s"]
                self.canvas.create_rectangle(n["x"] - s, n["y"] - s, n["x"] + s, n["y"] + s,
                                             fill="#b56333", outline="#2b1207")
                alive.append(n)
        self.nuts = alive

    def _render_tunnel(self, w: int, h: int, dt: float) -> None:
        self.tunnel_t += dt / 5.0
        cx, cy = w / 2 + math.sin(self.elapsed * 9) * 5, h / 2 + abs(math.sin(self.elapsed * 9)) * 6
        self.canvas.create_rectangle(0, 0, w, h, fill="#090706", outline="")

        for i in range(12):
            z = 1.0 - ((self.elapsed * 2.2 + i / 12.0) % 1.0)
            sc = 1.0 / (0.12 + z * 1.15)
            rw, rh = 140 * sc, 110 * sc
            col = "#4d3a2f" if i % 2 == 0 else "#33251e"
            self.canvas.create_rectangle(cx - rw / 2, cy - rh / 2, cx + rw / 2, cy + rh / 2,
                                         outline=col, width=max(2, int(12 * (1 - z))))
            if i % 2 == 0 and 0.1 < z < 0.85:
                side = -1 if (i // 2) % 2 == 0 else 1
                lx, ly = cx + side * rw * 0.45, cy - rh * 0.08
                gr = max(8, 36 * (1 - z))
                self.canvas.create_oval(lx - gr, ly - gr, lx + gr, ly + gr, fill="#e08a34", outline="")

        self.canvas.create_text(w / 2, h - 56, text=f"Entering Floor {self.selected_level}...",
                                fill="#fde68a", font=("Georgia", 16, "bold"))
        self.canvas.create_rectangle(w * 0.3, h - 30, w * 0.7, h - 24, fill="#2b2019", outline="")
        self.canvas.create_rectangle(w * 0.3, h - 30, w * 0.3 + w * 0.4 * min(1.0, self.tunnel_t), h - 24,
                                     fill="#e08a34", outline="")
        if self.tunnel_t >= 1.0:
            self.start_combat(self.selected_level)

    def _render_combat(self, w: int, h: int, dt: float) -> None:
        assert self.cfg is not None
        fighter = FIGHTER_MAP[self.progress.equipped_fighter]
        floor_y = h * 0.72
        self.player_lunge = max(0.0, self.player_lunge - dt * 3.8)
        self.enemy_lunge = max(0.0, self.enemy_lunge - dt * 3.5)

        bg = "#1b1110" if self.cfg.is_boss else "#161412"
        self.canvas.create_rectangle(0, 0, w, h, fill=bg, outline="")
        self.canvas.create_rectangle(0, floor_y, w, h, fill="#2a221d", outline="#4d3b2e", width=2)

        # Top HP bars
        self.canvas.create_text(30, 26, text=f"{fighter.name}  {self.player_hp}/100",
                                fill="#f2eae0", anchor="w", font=("Helvetica", 12, "bold"))
        self.canvas.create_rectangle(30, 38, 290, 54, fill="#2c2019", outline="")
        self.canvas.create_rectangle(30, 38, 30 + 260 * (self.player_hp / 100), 54, fill="#c94731", outline="")

        enemy_name = self.cfg.boss_name or self.cfg.enemy_roster[min(2, self.q_index // max(1, self.cfg.problem_count // 3))]
        self.canvas.create_text(w - 30, 26, text=f"{enemy_name.title()}  {self.enemy_hp}/{self.cfg.enemy_max_hp}",
                                fill="#f2eae0", anchor="e", font=("Helvetica", 12, "bold"))
        self.canvas.create_rectangle(w - 290, 38, w - 30, 54, fill="#2c2019", outline="")
        ratio = self.enemy_hp / max(1, self.cfg.enemy_max_hp)
        self.canvas.create_rectangle(w - 30 - 260 * ratio, 38, w - 30, 54,
                                     fill="#e06a24" if self.cfg.is_boss else "#8f6a4a", outline="")

        self.canvas.create_text(w / 2, 34,
                                text=f"Floor {self.cfg.level}  ·  Q{min(self.q_index + 1, self.cfg.problem_count)}/{self.cfg.problem_count}  ·  Tier {self.tier:.1f}  ·  Streak {self.c_streak}",
                                fill="#d8c4b0", font=("Courier", 11, "bold"))
        if self.calm_turns > 0 or self.calm_note:
            self.canvas.create_text(w / 2, 68, text=self.calm_note or f"Calm Mode active ({self.calm_turns} turns)",
                                    fill="#6ee7b7", font=("Helvetica", 11, "bold"))

        # Hero sprite (distinct per fighter)
        hx = w * 0.24 + self.player_lunge * 36
        hy = floor_y + math.sin(self.elapsed * 4) * 3
        self.canvas.create_rectangle(hx - 24, hy - 82, hx + 24, hy, fill=fighter.primary, outline=fighter.accent, width=3)
        self.canvas.create_oval(hx - 18, hy - 116, hx + 18, hy - 80, fill=fighter.primary, outline=fighter.accent, width=2)
        if fighter.id == "wizard":
            self.canvas.create_polygon(hx - 26, hy - 108, hx + 26, hy - 108, hx, hy - 156, fill="#6b21a8", outline="#facc15")
        elif fighter.id == "tantric":
            self.canvas.create_oval(hx - 36, hy - 122, hx + 36, hy - 50, outline="#fbbf24", width=2)
        elif fighter.id == "samurai":
            self.canvas.create_line(hx + 20, hy - 52, hx + 90, hy - 84, fill="#f8fafc", width=5)
        elif fighter.id == "boxer":
            self.canvas.create_oval(hx + 22, hy - 68, hx + 50, hy - 40, fill="#ef4444", outline="#fff")
        if self.shield:
            self.canvas.create_oval(hx - 54, hy - 134, hx + 54, hy + 10, outline="#facc15", width=3)

        # Enemy / Boss sprite
        ex = w * 0.76 - self.enemy_lunge * 36
        ey = floor_y + math.sin(self.elapsed * 2.5) * 3
        if self.cfg.is_boss:
            tele = self.time_left <= self.time_limit * 0.45
            if tele:
                self.canvas.create_oval(ex - 96, ey - 205, ex + 96, ey + 5, outline="#ef4444", width=4)
            self.canvas.create_rectangle(ex - 54, ey - 148, ex + 54, ey, fill="#2b2623", outline="#92400e", width=4)
            self.canvas.create_rectangle(ex - 26, ey - 110, ex + 26, ey - 68, fill="#f97316", outline="#1c1917", width=3)
            self.canvas.create_rectangle(ex - 30, ey - 188, ex + 30, ey - 148, fill="#292524", outline="#78716c", width=3)
        else:
            self.canvas.create_rectangle(ex - 24, ey - 84, ex + 24, ey, fill="#475569", outline="#94a3b8", width=2)
            self.canvas.create_oval(ex - 16, ey - 114, ex + 16, ey - 82, fill="#64748b", outline="#cbd5e1", width=2)

        # Timer bar
        t_ratio = self.time_left / max(0.1, self.time_limit)
        self.canvas.create_rectangle(w * 0.2, h * 0.80, w * 0.8, h * 0.82, fill="#2b2019", outline="")
        t_col = "#4ea88a" if self.calm_turns > 0 else ("#dc2626" if t_ratio < 0.28 else "#e08a34")
        self.canvas.create_rectangle(w * 0.2, h * 0.80, w * 0.2 + w * 0.6 * t_ratio, h * 0.82, fill=t_col, outline="")
        self.canvas.create_text(w * 0.82, h * 0.81, text=f"{self.time_left:.1f}s", fill="#d8c4b0",
                                anchor="w", font=("Courier", 11, "bold"))

        # Particles & floating combat callouts
        next_p = []
        for pt in self.particles:
            pt["life"] -= dt
            pt["x"] += pt["vx"] * dt
            pt["y"] += pt["vy"] * dt
            pt["vy"] += 260 * dt
            if pt["life"] > 0:
                self.canvas.create_oval(pt["x"] - 4, pt["y"] - 4, pt["x"] + 4, pt["y"] + 4, fill=pt["c"], outline="")
                next_p.append(pt)
        self.particles = next_p

        next_f = []
        for ft in self.floating:
            ft["t"] = float(ft["t"]) - dt
            ft["y"] = float(ft["y"]) - 42 * dt
            if float(ft["t"]) > 0:
                self.canvas.create_text(float(ft["x"]), float(ft["y"]), text=str(ft["txt"]),
                                        fill=str(ft["color"]), font=("Courier", 16, "bold"))
                next_f.append(ft)
        self.floating = next_f


if __name__ == "__main__":
    if "--test" in sys.argv:
        ok, summary = run_math_tests()
        print(summary)
        sys.exit(0 if ok else 1)

    root = tk.Tk()
    ArithmeticGameApp(root)
    root.mainloop()
