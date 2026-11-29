<script setup lang="ts">
/**
 * Уведомления читателя — значком справа внизу. В шапке места нет: на телефоне
 * там уже бургер, таверна и аватарка. Здесь значок виден с любой страницы и появляется
 * только у вошедших — гостю уведомления класть некуда.
 */

import type { AvatarFrame } from "#shared/utils/avatarFrames";

/** Три события: ответили на комментарий, лайкнули его или выдали рамку. У
 *  ответа заполнены поля комментария, у рамки — сама рамка; у лайка тело —
 *  свой комментарий, а имя и лицо — последнего лайкнувшего (у гостей их нет). */
type Item = {
  id: number;
  type: "reply" | "frame" | "like";
  isRead: boolean;
  createdAt: string;
  commentId: number | null;
  chapterId: string | null;
  authorName: string | null;
  body: string | null;
  avatarUrl: string | null;
  avatarFrame: AvatarFrame | null;
  answeredBody: string | null;
  frame: AvatarFrame | null;
  likes: number | null;
};

/** Непрочитанное от другого админа — одна строка на человека. */
type MessageItem = {
  fromUserId: number;
  name: string;
  avatarUrl: string | null;
  avatarFrame: AvatarFrame | null;
  count: number;
  body: string;
  createdAt: string;
};

const auth = useAuthStore();
const route = useRoute();
const now = useNow();

const open = ref(false);
const items = ref<Item[]>([]);
const messages = ref<MessageItem[]>([]);
const unread = ref(0);

// Приглашение покрутить барабан — строкой над уведомлениями, пока сегодня не
// крутил. В счёт на значке тоже входит: иначе о нём не узнать, не открыв шар.
const reel = ref<{ id: number; title: string; invite: string } | null>(null);
const reelOpen = ref(false);
// Стол, который ищет игроков, — тоже строкой над уведомлениями и тоже в
// счёт, пока он открыт.
type BoardInvite = {
  code: string;
  /** Название карты: «Том 1», «Тома 2–3». У стола колоды его нет. */
  map?: string;
  host: string | null;
  players: number;
  max: number;
};
const board = ref<BoardInvite | null>(null);
// Стол «Странствующей колоды», где ждут соперника, — так же, отдельной строкой.
const cards = ref<BoardInvite | null>(null);
const badge = computed(
  () =>
    unread.value +
    (reel.value ? 1 : 0) +
    (board.value ? 1 : 0) +
    (cards.value ? 1 : 0),
);
const loading = ref(false);

const load = async () => {
  if (!auth.isAuthed) {
    items.value = [];
    messages.value = [];
    unread.value = 0;
    reel.value = null;
    board.value = null;
    cards.value = null;
    return;
  }

  loading.value = true;
  try {
    const data = await $fetch<{
      unread: number;
      items: Item[];
      reel: { id: number; title: string; invite: string } | null;
      board?: BoardInvite | null;
      cards?: BoardInvite | null;
      messages?: MessageItem[];
    }>("/api/notifications");
    items.value = data.items;
    messages.value = data.messages ?? [];
    unread.value = data.unread;
    reel.value = data.reel ?? null;
    board.value = data.board ?? null;
    cards.value = data.cards ?? null;
  } catch {
    // Молча: не загрузились — значок просто не покажет числа, а страница цела.
  } finally {
    loading.value = false;
  }
};

/*
  Уезжает шар только на странице главы — там он висит прямо над текстом. На
  остальных страницах читать нечего, а исчезающий значок пришлось бы искать.

  Считаем по кускам пути, а не регуляркой: у читалки он /chapter/:id — ровно два
  куска, — а у комментариев главы /chapter/:id/comments, где их три. Так видно,
  что именно сравнивается, и не надо escape-ить слэши.
*/
const isChapterPage = computed(() => {
  const parts = route.path.split("/").filter(Boolean);
  return parts.length === 2 && parts[0] === "chapter";
});

/** В админке шару делать нечего: там работают, а не читают, и на телефоне он
 *  закрывал бы кнопки панели. Приглашение крутить барабан ждёт на сайте. */
const isAdminPage = computed(
  () => route.path === "/admin" || route.path.startsWith("/admin/"),
);

/** Куда ведёт уведомление: рамка — в профиль, где её надевают; ответ — к
 *  комментариям главы или к отзывам на главной. */
/** «Гриша и ещё 3 ставят лайк…»; лайкали одни гости — «…поставили 2 лайка».
 *  Настоящее время — чтобы не гадать с родом: «поставил» или «поставила». */
const likeLine = (n: Item) => {
  const total = n.likes ?? 0;
  if (!n.authorName) {
    return total > 1
      ? `Твоему комментарию поставили ${total} ${plural(total, "лайк", "лайка", "лайков")}`
      : "Твоему комментарию поставили лайк";
  }
  return total > 1
    ? `${n.authorName} и ещё ${total - 1} ставят лайк твоему комментарию`
    : `${n.authorName} ставит лайк твоему комментарию`;
};

const plural = (n: number, one: string, few: string, many: string) => {
  const m10 = n % 10;
  const m100 = n % 100;
  if (m10 === 1 && m100 !== 11) return one;
  if (m10 >= 2 && m10 <= 4 && (m100 < 12 || m100 > 14)) return few;
  return many;
};

const hrefOf = (n: Item) => {
  if (n.type === "frame") return "/profile";
  // Якорь ведёт к самому ответу: страница обсуждения прокрутит к нему и
  // подсветит. Адрес главы — чистым slug, как всюду: клиентский переход
  // серверный редирект не проходит, и сырой id остался бы в строке адреса.
  const anchor = `#comment-${n.commentId}`;
  return n.chapterId
    ? `/chapter/${encodeURIComponent(slugifyChapterId(n.chapterId))}/comments${anchor}`
    : `/${anchor}`;
};

const openItem = async (n: Item) => {
  open.value = false;

  // Убираем из списка сразу, не дожидаясь сервера: человек уже открыл, и ящик
  // должен опустеть в тот же миг. Не дошло до сервера — строка вернётся при
  // следующей загрузке, это не потеря.
  if (!n.isRead) {
    items.value = items.value.filter((x) => x.id !== n.id);
    unread.value = Math.max(0, unread.value - 1);
    try {
      await $fetch("/api/notifications/read", {
        method: "POST",
        body: { id: n.id },
      });
    } catch {}
  }

  await navigateTo(hrefOf(n));
};

// Сообщение прочитанным помечает сам разговор, когда его откроют, — здесь
// только убираем строку и ведём туда.
const openMessage = async (m: MessageItem) => {
  open.value = false;
  messages.value = messages.value.filter((x) => x.fromUserId !== m.fromUserId);
  unread.value = Math.max(0, unread.value - 1);
  await navigateTo(`/admin?tab=messages&with=${m.fromUserId}`);
};

const openReel = () => {
  open.value = false;
  reelOpen.value = true;
};

// Покрутил — строка приглашения должна уйти, а с ней и единица на значке.
const onReelClose = () => {
  reelOpen.value = false;
  load();
};

const readAll = async () => {
  unread.value = 0;
  items.value = [];
  messages.value = [];
  try {
    await $fetch("/api/notifications/read", { method: "POST" });
  } catch {}
};

/*
  Шар уезжает за край, пока читают вниз, и возвращается, когда ведут вверх, —
  как и остальные значки в углах главы. Только на странице главы: на остальных
  читать нечего, а исчезающий значок пришлось бы искать. Открытую панель тоже
  не прячем: человек её сейчас читает.

  Объявлено после isChapterPage и open: наблюдатель с immediate ниже дёргает
  tucked, а до этой строки его ещё нет.
*/
const { tucked, reset: resetTuck } = useScrollTuck(
  () => isChapterPage.value && !open.value,
);

const toggle = () => {
  open.value = !open.value;
  if (open.value) {
    tucked.value = false;
    load();
  }
};

/*
  Живой пуш. Свой сокет, а не тот, что открывают комментарии: значок висит на
  всех страницах, а комнату главы ему слушать незачем — отсюда notify=1.

  Комната личная, поэтому по адресу её не дают: сначала берём одноразовый билет
  обычным запросом (там кука, и сервер знает, кто спрашивает), потом предъявляем
  билет сообщением. С сервера приходит только «загляни ещё раз» — сам список
  перечитываем обычным обработчиком, чтобы выдержка и спойлер собирались в одном
  месте.
*/
let ws: WebSocket | null = null;
let retry = 0;
let retryTimer: ReturnType<typeof setTimeout> | null = null;
let closedByUs = false;

const connect = async () => {
  if (!import.meta.client || typeof WebSocket === "undefined") return;
  if (!auth.isAuthed || ws) return;

  let ticket: string;
  try {
    ticket = (await $fetch<{ ticket: string }>("/api/notifications/ws-ticket"))
      .ticket;
  } catch {
    // Не дали билет — живём на обновлении по переходам и возврату во вкладку.
    return;
  }

  const proto = location.protocol === "https:" ? "wss" : "ws";
  const socket = new WebSocket(`${proto}://${location.host}/_ws?notify=1`);
  ws = socket;

  socket.onopen = () => {
    retry = 0;
    socket.send(JSON.stringify({ subscribe: ticket }));
  };

  socket.onmessage = (e) => {
    try {
      const msg = JSON.parse(e.data);
      if (msg?.type === "notification") load();
      notifyBus.emit(msg);
    } catch {}
  };

  socket.onclose = () => {
    ws = null;
    if (closedByUs || !auth.isAuthed) return;

    // Отвалилось — пробуем снова, всё реже: 2, 4, 8… но не дольше минуты.
    // Билет одноразовый, поэтому каждый раз берём новый.
    const delay = Math.min(2000 * 2 ** retry, 60_000);
    retry++;
    retryTimer = setTimeout(connect, delay);
  };

  socket.onerror = () => {
    try {
      socket.close();
    } catch {}
  };
};

const disconnect = () => {
  closedByUs = true;
  if (retryTimer) clearTimeout(retryTimer);
  retryTimer = null;
  try {
    ws?.close();
  } catch {}
  ws = null;
};

// Вернулись во вкладку — перечитываем. Страховка на случай, когда сокет отвалился
// незаметно: телефон засыпает и рвёт соединения, о которых браузер не сообщает.
const onVisible = () => {
  if (document.visibilityState === "visible" && auth.isAuthed) load();
};

// Обновляем при входе и на переходах между страницами: таймера нет — читатель и
// так ходит по главам, а лишние запросы в фоне телефону ни к чему.
watch(
  () => auth.isAuthed,
  (authed) => {
    load();
    if (authed) {
      closedByUs = false;
      connect();
    } else disconnect();
  },
  { immediate: true },
);
watch(
  () => route.fullPath,
  () => {
    // Ушли со главы спрятанным — на новой странице шар должен быть виден.
    resetTuck();
    if (auth.isAuthed) load();
  },
);

/*
  На узком экране панель раскрывается на весь экран. Тогда страница под ней не
  должна ехать: иначе палец, ведущий список, уносит за собой главу. Порог тот
  же, что в стилях, — держим их в одном числе, чтобы не разъезжались.

  useScrollLock тут не годится: он вешается на монтирование, а значок висит на
  странице всегда и открывается лишь иногда.
*/
const FULLSCREEN_MAX = 560;

watch(open, (isOpen) => {
  if (!import.meta.client) return;

  const full = window.matchMedia(`(max-width: ${FULLSCREEN_MAX}px)`).matches;
  document.body.style.overflow = isOpen && full ? "hidden" : "";
});

const onKeydown = (e: KeyboardEvent) => {
  if (e.key === "Escape") open.value = false;
};

const onOutside = (e: MouseEvent) => {
  const el = document.querySelector(".notif-widget");
  if (el && !el.contains(e.target as Node)) open.value = false;
};

onMounted(() => {
  document.addEventListener("keydown", onKeydown);
  document.addEventListener("click", onOutside);
  document.addEventListener("visibilitychange", onVisible);
});

onUnmounted(() => {
  document.removeEventListener("keydown", onKeydown);
  document.removeEventListener("click", onOutside);
  document.removeEventListener("visibilitychange", onVisible);
  // Уходим со страницы с открытой панелью — прокрутку надо вернуть.
  if (import.meta.client) document.body.style.overflow = "";
  disconnect();
});
</script>

<template>
  <div
    v-if="auth.isAuthed && !isAdminPage"
    class="notif-widget"
    :class="{ tucked, 'is-open': open }"
  >
    <Transition name="notif-panel">
      <div
        v-if="open"
        class="panel thin-scroll"
        role="dialog"
        aria-label="Уведомления"
      >
        <div class="panel-head">
          <span class="panel-title">Уведомления</span>
          <button
            v-if="unread > 0"
            class="read-all"
            type="button"
            @click="readAll"
          >
            прочитать все
          </button>
          <!-- На весь экран «снаружи» нет, и закрыть панель больше нечем. -->
          <button
            class="panel-close"
            type="button"
            aria-label="Закрыть"
            @click="open = false"
          >
            ×
          </button>
        </div>

        <p
          v-if="
            loading &&
            !items.length &&
            !messages.length &&
            !reel &&
            !board &&
            !cards
          "
          class="panel-note"
        >
          Смотрим…
        </p>
        <p
          v-else-if="
            !items.length && !messages.length && !reel && !board && !cards
          "
          class="panel-note"
        >
          Пока тихо. Здесь появятся ответы и лайки на твои комментарии и новые
          рамки.
        </p>

        <!-- Чужие реплики в записях Clarity не показываем. -->
        <ul v-else class="list" data-clarity-mask="true">
          <li v-if="board">
            <NuxtLink
              class="item item--reel"
              :to="`/board/${board.code}`"
              @click="open = false"
            >
              <svg class="reel-icon" viewBox="0 0 28 28" aria-hidden="true">
                <rect
                  x="5"
                  y="5"
                  width="18"
                  height="18"
                  rx="4"
                  fill="#1f1813"
                  stroke="#e8b07a"
                  stroke-width="1.5"
                />
                <circle cx="10" cy="10" r="1.8" fill="#d6883e" />
                <circle cx="18" cy="18" r="1.8" fill="#d6883e" />
                <circle cx="14" cy="14" r="1.8" fill="#d6883e" />
              </svg>
              <span class="item-text">
                <span class="item-top"><b>Ищут игрока за стол</b></span>
                <span class="item-body">
                  Настольная игра<template v-if="board.map"
                    >, {{ board.map.toLowerCase() }}</template
                  ><template v-if="board.host"
                    >, накрывает {{ board.host }}</template
                  >. За столом {{ board.players }} из {{ board.max }}.
                </span>
                <span class="item-go">Сесть за стол →</span>
              </span>
            </NuxtLink>
          </li>
          <li v-if="cards">
            <NuxtLink
              class="item item--reel"
              :to="`/cards/${cards.code}`"
              @click="open = false"
            >
              <svg class="reel-icon" viewBox="0 0 28 28" aria-hidden="true">
                <rect
                  x="4"
                  y="7"
                  width="12"
                  height="17"
                  rx="2.5"
                  fill="#1f1813"
                  stroke="#e8b07a"
                  stroke-width="1.5"
                  transform="rotate(-12 10 15.5)"
                />
                <rect
                  x="12"
                  y="4"
                  width="12"
                  height="17"
                  rx="2.5"
                  fill="#1f1813"
                  stroke="#e8b07a"
                  stroke-width="1.5"
                  transform="rotate(10 18 12.5)"
                />
                <circle cx="18" cy="12.5" r="2.2" fill="#d6883e" />
              </svg>
              <span class="item-text">
                <span class="item-top"><b>Ищут соперника</b></span>
                <span class="item-body">
                  Странствующая колода<template v-if="cards.host"
                    >, за столом ждёт {{ cards.host }}</template
                  >.
                </span>
                <span class="item-go">Сесть за стол →</span>
              </span>
            </NuxtLink>
          </li>
          <li v-if="reel">
            <button class="item item--reel" type="button" @click="openReel">
              <svg class="reel-icon" viewBox="0 0 28 28" aria-hidden="true">
                <rect
                  x="6"
                  y="2"
                  width="16"
                  height="24"
                  rx="4"
                  fill="#1f1813"
                  stroke="#e8b07a"
                  stroke-width="1.5"
                />
                <path
                  d="M4 11h20M4 17h20"
                  stroke="#e8b07a"
                  stroke-width="1.5"
                />
                <circle cx="14" cy="14" r="2.6" fill="#d6883e" />
              </svg>
              <span class="item-text">
                <span class="item-top"
                  ><b>Барабан «{{ reel.title }}»</b></span
                >
                <span class="item-body">{{ reel.invite }}</span>
                <span class="item-go">Крутить →</span>
              </span>
            </button>
          </li>
          <li v-for="m in messages" :key="'m' + m.fromUserId">
            <button class="item" type="button" @click="openMessage(m)">
              <UserAvatar
                class="item-pic"
                :src="m.avatarUrl"
                :name="m.name"
                :frame="m.avatarFrame"
                :size="28"
                alt=""
              />
              <span class="item-text">
                <span class="item-top">
                  <b>{{ m.name }}</b> пишет<template v-if="m.count > 1">
                    ({{ m.count }})</template
                  >
                  <span class="item-time">{{ timeAgo(m.createdAt, now) }}</span>
                </span>
                <span class="item-body">{{ m.body }}</span>
                <span class="item-go">Ответить →</span>
              </span>
            </button>
          </li>
          <li v-for="n in items" :key="n.id">
            <!-- Рамка — на своём же лице читателя: так сразу видно, что именно
                 досталось, а не «какая-то рамка». -->
            <button
              v-if="n.type === 'frame' && n.frame"
              class="item"
              type="button"
              @click="openItem(n)"
            >
              <UserAvatar
                class="item-pic item-pic--mine"
                :src="auth.user?.avatarUrl"
                :name="auth.name"
                :frame="n.frame"
                :size="28"
                alt=""
              />
              <span class="item-text">
                <span class="item-top">
                  <b>Новая рамка</b>
                  <span class="item-time">{{ timeAgo(n.createdAt, now) }}</span>
                </span>
                <span class="item-body"
                  >Тебе досталась «{{ n.frame.name }}»</span
                >
                <span class="item-answered">надеть можно в профиле</span>
              </span>
            </button>

            <button
              v-else-if="n.type === 'like'"
              class="item"
              type="button"
              @click="openItem(n)"
            >
              <UserAvatar
                v-if="n.authorName"
                class="item-pic"
                :src="n.avatarUrl"
                :name="n.authorName"
                :frame="n.avatarFrame"
                :size="28"
                alt=""
              />
              <span v-else class="like-icon" aria-hidden="true">♥</span>
              <span class="item-text">
                <span class="item-top">
                  {{ likeLine(n) }}
                  <span class="item-time">{{ timeAgo(n.createdAt, now) }}</span>
                </span>
                <span class="item-answered">«{{ n.body }}»</span>
              </span>
            </button>

            <button v-else class="item" type="button" @click="openItem(n)">
              <UserAvatar
                class="item-pic"
                :src="n.avatarUrl"
                :name="n.authorName"
                :frame="n.avatarFrame"
                :size="28"
                alt=""
              />
              <span class="item-text">
                <span class="item-top">
                  <b>{{ n.authorName }}</b> ответил
                  <span class="item-time">{{ timeAgo(n.createdAt, now) }}</span>
                </span>
                <span class="item-body">{{ n.body }}</span>
                <!-- Своя реплика — напоминание, о чём был разговор. У ответов,
                     написанных до появления столбца, её нет. -->
                <span v-if="n.answeredBody" class="item-answered">
                  на твоё «{{ n.answeredBody }}»
                </span>
              </span>
            </button>
          </li>
        </ul>
      </div>
    </Transition>

    <button
      class="orb-btn"
      :class="{ 'has-unread': badge > 0 }"
      type="button"
      :aria-label="
        badge ? `Уведомления, непрочитанных: ${badge}` : 'Уведомления'
      "
      @click.stop="toggle"
    >
      <NuxtImg src="/orb.webp" class="orb" width="56" height="64" alt="" />
      <span class="glow" aria-hidden="true" />
      <span v-if="badge > 0" class="badge">{{ badge > 9 ? "9+" : badge }}</span>
    </button>

    <ReelModal v-if="reelOpen" @close="onReelClose" />
  </div>
</template>

<style scoped>
.notif-widget {
  position: fixed;
  right: 18px;
  /* Над жест-баром телефона: без safe-area значок ложится под системную полосу. */
  bottom: calc(18px + env(safe-area-inset-bottom));
  z-index: var(--z-float);
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  gap: 10px;
  transition:
    transform 0.25s ease,
    opacity 0.25s ease;
}

/* Пока панель открыта, виджет поднимается над шапкой сайта (у неё z-index 100):
   иначе раскрытая на весь экран панель уходила бы под неё верхним краем. */
.notif-widget.is-open {
  z-index: var(--z-overlay);
}

/* Уезжает за правый край вместе со своим отступом, чтобы не осталось края. */
.notif-widget.tucked {
  transform: translateX(calc(100% + 18px));
  opacity: 0;
  pointer-events: none;
}

/* Кому анимация мешает — шар просто исчезает и появляется. */
@media (prefers-reduced-motion: reduce) {
  .notif-widget {
    transition: none;
  }
}

/* ── Шар ────────────────────────────────────── */

/* Кнопка без своей рамки и фона: шар нарисован сам по себе, круг вокруг него
   выглядел бы второй окантовкой поверх стеклянной. */
.orb-btn {
  position: relative;
  width: 56px;
  padding: 0;
  border: none;
  background: none;
  line-height: 0;
  cursor: pointer;
  transition: transform 0.15s;
}

.orb-btn:hover {
  transform: translateY(-2px);
}

.orb {
  display: block;
  width: 100%;
  height: auto;
  /* Тень под шаром, чтобы он стоял, а не висел. Фильтр висит на картинке, а не
     на кнопке: на кнопке он накрыл бы группой и слой свечения. */
  filter: drop-shadow(0 4px 10px rgba(0, 0, 0, 0.45));
}

/*
  Свет ВНУТРИ стекла — отдельным слоем поверх картинки.

  Наложение обычное, не screen. Сначала было screen, и свечения не было видно
  вовсе: середина шара почти белая, а screen только добавляет света — добавлять
  к белому нечего. Проверено композитом поверх самой orb.webp.

  Круг посажен по шару, а не по картинке: шар — окружность во всю ширину с
  центром на 43% высоты, ниже начинается подставка. Замерено профилем
  непрозрачности orb.webp (на 72% высоты расчёт даёт 143px, замер — 140px).
  Диаметр берём чуть меньше стекла, а к краю градиент уходит в ноль — поэтому
  кромка и блики остаются на месте, светится именно глубина.
*/
.glow {
  position: absolute;
  left: 50%;
  top: 43%;
  width: 92%;
  aspect-ratio: 1;
  transform: translate(-50%, -50%);
  border-radius: var(--radius-round);
  background: radial-gradient(
    circle at 50% 50%,
    rgba(226, 176, 255, 0.97) 0%,
    rgba(176, 82, 255, 0.92) 20%,
    rgba(138, 28, 250, 0.72) 46%,
    rgba(104, 0, 235, 0) 76%
  );
  opacity: 0;
  pointer-events: none;
}

.orb-btn.has-unread .glow {
  animation: orb-glow 2.2s ease-in-out infinite;
}

@keyframes orb-glow {
  0%,
  100% {
    opacity: 0.45;
  }
  50% {
    opacity: 1;
  }
}

/* Наружу фиолетовый не выходит: под шаром остаётся только своя тёмная тень,
   чтобы он стоял на странице, а не висел. Весь свет — внутри стекла. */

/* Кому мигание мешает — шар светится ровно, смысл не теряется. */
@media (prefers-reduced-motion: reduce) {
  .orb-btn.has-unread .glow {
    animation: none;
    opacity: 0.8;
  }
}

.badge {
  position: absolute;
  top: 0;
  right: 0;
  min-width: 18px;
  height: 18px;
  padding: 0 5px;
  border-radius: var(--radius-pill);
  background: var(--ember);
  color: var(--bg-dark);
  font-size: 11px;
  font-weight: 600;
  line-height: 18px;
  text-align: center;
}

/* ── Панель ─────────────────────────────────── */
.panel {
  width: min(340px, calc(100vw - 36px));
  max-height: min(60vh, 420px);
  overflow-y: auto;
  overscroll-behavior: contain;
  background: var(--bg-dark-2);
  border: 1px solid var(--line);
  border-radius: var(--radius-md);
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.45);
}

.panel-head {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 12px 14px;
  border-bottom: 1px solid var(--line);
  position: sticky;
  top: 0;
  background: var(--bg-dark-2);
}

.panel-title {
  font-size: 13px;
  font-weight: 600;
  color: var(--parchment);
  flex: 1;
}

.read-all {
  background: none;
  border: none;
  padding: 0;
  font-size: 11px;
  color: var(--text-muted);
  text-decoration: underline;
  cursor: pointer;
}

.read-all:hover {
  color: var(--ember-soft);
}

/* Крестик нужен только раскрытой на весь экран панели: в маленькой закрывает
   клик мимо неё. */
.panel-close {
  display: none;
  background: none;
  border: none;
  padding: 0 2px;
  font-size: 22px;
  line-height: 1;
  color: var(--text-muted);
  cursor: pointer;
}

.panel-close:hover {
  color: var(--parchment);
}

.panel-note {
  margin: 0;
  padding: 18px 14px;
  font-size: 12px;
  line-height: 1.5;
  color: var(--text-muted);
}

.list {
  list-style: none;
  margin: 0;
  padding: 0;
}

.item {
  display: flex;
  gap: 10px;
  width: 100%;
  text-align: left;
  padding: 11px 14px;
  background: none;
  border: none;
  border-bottom: 1px solid var(--line-faint);
  cursor: pointer;
  transition: background 0.15s;
}

.item:hover {
  background: rgba(241, 230, 210, 0.04);
}

/* Барабан — не новость, а приглашение: тёплая полоса выделяет его над списком. */
.item--reel {
  background: linear-gradient(
    90deg,
    rgba(214, 136, 62, 0.16),
    rgba(214, 136, 62, 0.04)
  );
}

.item--reel:hover {
  background: linear-gradient(
    90deg,
    rgba(214, 136, 62, 0.24),
    rgba(214, 136, 62, 0.08)
  );
}

.reel-icon {
  flex: 0 0 28px;
  width: 28px;
  height: 28px;
}

.item-go {
  font-size: 12px;
  font-weight: 500;
  color: var(--ember-soft);
}

/* Лайкали одни гости — лица нет, вместо него сердечко в том же кружке. */
.like-icon {
  flex: 0 0 28px;
  width: 28px;
  height: 28px;
  border-radius: var(--radius-round);
  display: grid;
  place-items: center;
  background: rgba(214, 136, 62, 0.16);
  color: var(--ember-soft);
  font-size: 14px;
}

.item-pic {
  background: linear-gradient(135deg, var(--ember-soft), var(--moss));
  color: var(--bg-dark);
}

/* Своё лицо в списке — как в шапке, а не как чужое под комментарием: так
   уведомление о рамке не путается с ответом. */
.item-pic--mine {
  background: var(--fill-strong);
  color: var(--parchment);
}

.item-text {
  min-width: 0;
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 3px;
}

.item-top {
  font-size: 12px;
  color: var(--parchment-2);
}

.item-top b {
  color: var(--parchment);
  font-weight: 600;
}

.item-time {
  color: var(--text-muted);
  margin-left: 4px;
}

.item-body {
  font-size: 12px;
  line-height: 1.45;
  color: var(--text-muted);
  /* Две строки и многоточие: уведомление — не место читать ответ целиком. */
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

/* Своя реплика — тише самого ответа: это подпись, а не новость. */
.item-answered {
  font-size: 11px;
  line-height: 1.4;
  color: var(--text-muted);
  opacity: 0.7;
  display: -webkit-box;
  -webkit-line-clamp: 1;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

/*
  Узкий экран: панель на весь экран, а не форточкой в углу. В списке помещается
  вся десятка, выдержки не режутся до одной строки, и палец не промахивается.

  position: fixed внутри .notif-widget работает потому, что transform у него
  появляется только в спрятанном виде, а открытой панели спрятанным быть нельзя
  — иначе fixed считался бы от виджета, а не от окна.
*/
@media (max-width: 560px) {
  .panel {
    position: fixed;
    inset: 0;
    width: 100%;
    max-width: none;
    height: 100%;
    max-height: none;
    border: none;
    border-radius: 0;
    box-shadow: none;
    display: flex;
    flex-direction: column;
    padding-bottom: env(safe-area-inset-bottom);
  }

  .panel-head {
    padding: 16px 16px 14px;
  }

  .panel-title {
    font-size: 16px;
  }

  .panel-close {
    display: block;
  }

  .list {
    flex: 1;
    overflow-y: auto;
  }

  .item {
    padding: 14px 16px;
  }

  /* На весь экран места хватает: выдержку из ответа не режем до двух строк. */
  .item-body {
    -webkit-line-clamp: 3;
  }
}

.notif-panel-enter-active,
.notif-panel-leave-active {
  transition:
    opacity 0.18s ease,
    transform 0.18s ease;
}

.notif-panel-enter-from,
.notif-panel-leave-to {
  opacity: 0;
  transform: translateY(8px);
}
</style>
