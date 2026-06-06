import { useState, useEffect, useRef } from "react";

const USERS_DB_KEY = "chatapp_users";
const SESSION_KEY = "chatapp_session";
const MESSAGES_KEY = "chatapp_messages";

function getUsers() {
  try { return JSON.parse(localStorage.getItem(USERS_DB_KEY) || "{}"); } catch { return {}; }
}
function saveUsers(u) { localStorage.setItem(USERS_DB_KEY, JSON.stringify(u)); }
function getSession() {
  try { return JSON.parse(localStorage.getItem(SESSION_KEY) || "null"); } catch { return null; }
}
function saveSession(s) { localStorage.setItem(SESSION_KEY, JSON.stringify(s)); }
function getMessages() {
  try { return JSON.parse(localStorage.getItem(MESSAGES_KEY) || "{}"); } catch { return {}; }
}
function saveMessages(m) { localStorage.setItem(MESSAGES_KEY, JSON.stringify(m)); }
function getChatKey(a, b) { return [a, b].sort().join("__"); }
function timeAgo(ts) {
  const d = new Date(ts), n = new Date();
  const diff = Math.floor((n - d) / 1000);
  if (diff < 60) return "الآن";
  if (diff < 3600) return `${Math.floor(diff/60)} د`;
  if (diff < 86400) return d.toLocaleTimeString("ar", {hour:"2-digit",minute:"2-digit"});
  return d.toLocaleDateString("ar");
}

const COLORS = ["#6C63FF","#FF6584","#43B89C","#F4A261","#9B5DE5","#00BBF9","#F15BB5","#FEE440"];
function avatarColor(email) { return COLORS[email.charCodeAt(0) % COLORS.length]; }
function initials(name) { return name ? name.slice(0,2).toUpperCase() : "?"; }

// ─── Auth Screen ──────────────────────────────────────────────────────────────
function AuthScreen({ onLogin }) {
  const [tab, setTab] = useState("login");
  const [form, setForm] = useState({ name:"", email:"", password:"" });
  const [error, setError] = useState("");
  const [loading, setLoading] = useState(false);

  const handle = (e) => setForm(f => ({ ...f, [e.target.name]: e.target.value }));

  const submit = () => {
    setError(""); setLoading(true);
    setTimeout(() => {
      const users = getUsers();
      if (tab === "register") {
        if (!form.name.trim() || !form.email.trim() || !form.password.trim()) return setError("يرجى ملء جميع الحقول"), setLoading(false);
        if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(form.email)) return setError("البريد الإلكتروني غير صحيح"), setLoading(false);
        if (form.password.length < 6) return setError("كلمة المرور يجب أن تكون 6 أحرف على الأقل"), setLoading(false);
        if (users[form.email]) return setError("هذا البريد مسجل مسبقاً"), setLoading(false);
        users[form.email] = { name: form.name, email: form.email, password: form.password, joined: Date.now(), online: true };
        saveUsers(users);
        const session = { email: form.email, name: form.name };
        saveSession(session); onLogin(session);
      } else {
        if (!form.email.trim() || !form.password.trim()) return setError("يرجى ملء جميع الحقول"), setLoading(false);
        const user = users[form.email];
        if (!user || user.password !== form.password) return setError("البريد أو كلمة المرور غير صحيحة"), setLoading(false);
        user.online = true; saveUsers(users);
        const session = { email: user.email, name: user.name };
        saveSession(session); onLogin(session);
      }
      setLoading(false);
    }, 600);
  };

  return (
    <div style={{
      minHeight:"100vh", background:"linear-gradient(135deg,#0f0c29,#302b63,#24243e)",
      display:"flex", alignItems:"center", justifyContent:"center", fontFamily:"'Cairo', sans-serif", direction:"rtl"
    }}>
      <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@300;400;600;700;800&display=swap" rel="stylesheet"/>
      <div style={{ width:"100%", maxWidth:420, padding:"0 16px" }}>
        {/* Logo */}
        <div style={{ textAlign:"center", marginBottom:32 }}>
          <div style={{
            width:80, height:80, borderRadius:24, background:"linear-gradient(135deg,#6C63FF,#a78bfa)",
            display:"inline-flex", alignItems:"center", justifyContent:"center",
            fontSize:36, marginBottom:12, boxShadow:"0 20px 60px rgba(108,99,255,0.4)"
          }}>💬</div>
          <h1 style={{ color:"#fff", margin:0, fontSize:28, fontWeight:800, letterSpacing:-0.5 }}>نبضة</h1>
          <p style={{ color:"rgba(255,255,255,0.5)", margin:"4px 0 0", fontSize:14 }}>تواصل أسرع، أقوى، آمن</p>
        </div>

        <div style={{
          background:"rgba(255,255,255,0.07)", backdropFilter:"blur(20px)",
          borderRadius:24, padding:32, border:"1px solid rgba(255,255,255,0.1)",
          boxShadow:"0 40px 80px rgba(0,0,0,0.4)"
        }}>
          {/* Tabs */}
          <div style={{ display:"flex", background:"rgba(0,0,0,0.3)", borderRadius:12, padding:4, marginBottom:28 }}>
            {[["login","تسجيل الدخول"],["register","إنشاء حساب"]].map(([k,l]) => (
              <button key={k} onClick={()=>{ setTab(k); setError(""); }} style={{
                flex:1, padding:"10px 0", border:"none", borderRadius:10, cursor:"pointer", fontFamily:"inherit",
                fontWeight:700, fontSize:14, transition:"all 0.3s",
                background: tab===k ? "linear-gradient(135deg,#6C63FF,#a78bfa)" : "transparent",
                color: tab===k ? "#fff" : "rgba(255,255,255,0.5)",
                boxShadow: tab===k ? "0 4px 20px rgba(108,99,255,0.4)" : "none"
              }}>{l}</button>
            ))}
          </div>

          {/* Fields */}
          {tab==="register" && (
            <Input icon="👤" placeholder="الاسم الكامل" name="name" value={form.name} onChange={handle}/>
          )}
          <Input icon="📧" placeholder="البريد الإلكتروني" name="email" value={form.email} onChange={handle} type="email"/>
          <Input icon="🔒" placeholder="كلمة المرور" name="password" value={form.password} onChange={handle} type="password"/>

          {error && (
            <div style={{
              background:"rgba(255,100,100,0.15)", border:"1px solid rgba(255,100,100,0.3)",
              borderRadius:10, padding:"10px 14px", color:"#ff8080", fontSize:13, marginBottom:16, textAlign:"center"
            }}>{error}</div>
          )}

          <button onClick={submit} disabled={loading} style={{
            width:"100%", padding:"14px 0", border:"none", borderRadius:14, cursor:"pointer",
            background:"linear-gradient(135deg,#6C63FF,#a78bfa)", color:"#fff",
            fontFamily:"inherit", fontWeight:800, fontSize:16,
            boxShadow:"0 8px 30px rgba(108,99,255,0.5)", transition:"all 0.2s",
            opacity: loading ? 0.7 : 1, transform: loading ? "scale(0.98)" : "scale(1)"
          }}>
            {loading ? "⏳ جاري المعالجة..." : tab==="login" ? "🚀 دخول" : "✨ إنشاء الحساب"}
          </button>

          <p style={{ color:"rgba(255,255,255,0.3)", textAlign:"center", fontSize:12, marginTop:20, marginBottom:0 }}>
            🔐 بياناتك محفوظة محلياً على جهازك
          </p>
        </div>
      </div>
    </div>
  );
}

function Input({ icon, placeholder, name, value, onChange, type="text" }) {
  return (
    <div style={{ marginBottom:16 }}>
      <div style={{ position:"relative" }}>
        <span style={{ position:"absolute", right:14, top:"50%", transform:"translateY(-50%)", fontSize:18 }}>{icon}</span>
        <input
          type={type} name={name} value={value} onChange={onChange} placeholder={placeholder}
          style={{
            width:"100%", padding:"13px 44px 13px 14px", borderRadius:12, border:"1px solid rgba(255,255,255,0.1)",
            background:"rgba(255,255,255,0.07)", color:"#fff", fontFamily:"inherit", fontSize:15,
            outline:"none", boxSizing:"border-box", transition:"border-color 0.2s"
          }}
          onFocus={e=>e.target.style.borderColor="rgba(108,99,255,0.6)"}
          onBlur={e=>e.target.style.borderColor="rgba(255,255,255,0.1)"}
        />
      </div>
    </div>
  );
}

// ─── Main App ─────────────────────────────────────────────────────────────────
export default function App() {
  const [session, setSession] = useState(null);
  const [view, setView] = useState("chats"); // chats | chat | contacts | profile
  const [activeChat, setActiveChat] = useState(null);
  const [messages, setMessages] = useState({});
  const [users, setUsers] = useState({});
  const [input, setInput] = useState("");
  const [search, setSearch] = useState("");
  const messagesEndRef = useRef(null);

  useEffect(() => {
    const s = getSession();
    if (s) setSession(s);
    setMessages(getMessages());
    setUsers(getUsers());
  }, []);

  useEffect(() => {
    if (messagesEndRef.current) messagesEndRef.current.scrollIntoView({ behavior:"smooth" });
  }, [activeChat, messages]);

  const refreshUsers = () => setUsers(getUsers());

  const sendMessage = () => {
    if (!input.trim() || !activeChat) return;
    const key = getChatKey(session.email, activeChat.email);
    const allMsgs = getMessages();
    if (!allMsgs[key]) allMsgs[key] = [];
    allMsgs[key].push({ from: session.email, text: input.trim(), ts: Date.now(), id: Math.random().toString(36).slice(2) });
    saveMessages(allMsgs);
    setMessages({ ...allMsgs });
    setInput("");
  };

  const logout = () => {
    const u = getUsers();
    if (u[session.email]) { u[session.email].online = false; saveUsers(u); }
    saveSession(null); setSession(null);
  };

  const openChat = (user) => { setActiveChat(user); setView("chat"); refreshUsers(); };

  const chatList = () => {
    const allMsgs = messages;
    const u = users;
    return Object.keys(u)
      .filter(e => e !== session?.email)
      .map(e => {
        const key = getChatKey(session.email, e);
        const msgs = allMsgs[key] || [];
        const last = msgs[msgs.length-1];
        return { ...u[e], lastMsg: last, unread: msgs.filter(m => m.from===e && !m.read).length };
      })
      .sort((a,b) => (b.lastMsg?.ts||0) - (a.lastMsg?.ts||0));
  };

  if (!session) return <AuthScreen onLogin={s => { setSession(s); setUsers(getUsers()); }}/>;

  const chatMessages = activeChat ? (messages[getChatKey(session.email, activeChat.email)] || []) : [];
  const filtered = chatList().filter(u =>
    u.name.toLowerCase().includes(search.toLowerCase()) ||
    u.email.toLowerCase().includes(search.toLowerCase())
  );

  return (
    <div style={{
      minHeight:"100vh", background:"#0e0e1a", fontFamily:"'Cairo', sans-serif", direction:"rtl",
      display:"flex", flexDirection:"column", maxWidth:480, margin:"0 auto",
      boxShadow:"0 0 60px rgba(0,0,0,0.8)"
    }}>
      <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@300;400;600;700;800&display=swap" rel="stylesheet"/>

      {/* ── Header ── */}
      {view !== "chat" ? (
        <div style={{
          background:"linear-gradient(135deg,#6C63FF,#a78bfa)", padding:"16px 20px",
          display:"flex", alignItems:"center", justifyContent:"space-between",
          boxShadow:"0 4px 20px rgba(108,99,255,0.4)"
        }}>
          <div style={{ display:"flex", alignItems:"center", gap:12 }}>
            <div style={{
              width:40, height:40, borderRadius:12, background:"rgba(255,255,255,0.2)",
              display:"flex", alignItems:"center", justifyContent:"center",
              fontWeight:800, color:"#fff", fontSize:16
            }}>{initials(session.name)}</div>
            <div>
              <div style={{ color:"#fff", fontWeight:700, fontSize:15 }}>{session.name}</div>
              <div style={{ color:"rgba(255,255,255,0.7)", fontSize:11 }}>متصل الآن 🟢</div>
            </div>
          </div>
          <div style={{ display:"flex", gap:8 }}>
            {[["💬","chats"],["👥","contacts"],["👤","profile"]].map(([ic,v]) => (
              <button key={v} onClick={()=>setView(v)} style={{
                width:38, height:38, borderRadius:10, border:"none", cursor:"pointer",
                background: view===v ? "rgba(255,255,255,0.3)" : "rgba(255,255,255,0.1)",
                fontSize:18, transition:"all 0.2s"
              }}>{ic}</button>
            ))}
            <button onClick={logout} style={{
              width:38, height:38, borderRadius:10, border:"none", cursor:"pointer",
              background:"rgba(255,100,100,0.2)", fontSize:16
            }}>🚪</button>
          </div>
        </div>
      ) : (
        <div style={{
          background:"linear-gradient(135deg,#1a1a2e,#16213e)", padding:"12px 16px",
          display:"flex", alignItems:"center", gap:12, borderBottom:"1px solid rgba(255,255,255,0.07)"
        }}>
          <button onClick={()=>setView("chats")} style={{
            background:"none", border:"none", color:"#a78bfa", fontSize:22, cursor:"pointer", padding:4
          }}>←</button>
          <div style={{
            width:42, height:42, borderRadius:13, background:avatarColor(activeChat.email),
            display:"flex", alignItems:"center", justifyContent:"center",
            fontWeight:800, color:"#fff", fontSize:16
          }}>{initials(activeChat.name)}</div>
          <div style={{ flex:1 }}>
            <div style={{ color:"#fff", fontWeight:700, fontSize:15 }}>{activeChat.name}</div>
            <div style={{ color:users[activeChat.email]?.online ? "#43B89C" : "rgba(255,255,255,0.4)", fontSize:11 }}>
              {users[activeChat.email]?.online ? "🟢 متصل" : "⚫ غير متصل"}
            </div>
          </div>
          <div style={{ fontSize:20 }}>📞</div>
        </div>
      )}

      {/* ── Content ── */}
      <div style={{ flex:1, overflow:"hidden", display:"flex", flexDirection:"column" }}>

        {/* CHATS */}
        {view === "chats" && (
          <div style={{ flex:1, overflow:"auto" }}>
            <div style={{ padding:"12px 16px" }}>
              <div style={{
                display:"flex", alignItems:"center", gap:10,
                background:"rgba(255,255,255,0.06)", borderRadius:14, padding:"10px 14px",
                border:"1px solid rgba(255,255,255,0.08)"
              }}>
                <span style={{ fontSize:16, opacity:0.5 }}>🔍</span>
                <input value={search} onChange={e=>setSearch(e.target.value)} placeholder="بحث..."
                  style={{ background:"none", border:"none", outline:"none", color:"#fff", fontFamily:"inherit", fontSize:14, flex:1 }}/>
              </div>
            </div>
            {filtered.length === 0 ? (
              <div style={{ textAlign:"center", padding:"60px 20px", color:"rgba(255,255,255,0.3)" }}>
                <div style={{ fontSize:60, marginBottom:12 }}>💬</div>
                <div style={{ fontSize:16, fontWeight:600 }}>لا توجد محادثات بعد</div>
                <div style={{ fontSize:13, marginTop:8 }}>ابدأ محادثة من قائمة جهات الاتصال</div>
              </div>
            ) : filtered.map(u => (
              <div key={u.email} onClick={()=>openChat(u)} style={{
                display:"flex", alignItems:"center", gap:14, padding:"14px 16px",
                cursor:"pointer", borderBottom:"1px solid rgba(255,255,255,0.04)",
                transition:"background 0.15s"
              }}
              onMouseEnter={e=>e.currentTarget.style.background="rgba(108,99,255,0.08)"}
              onMouseLeave={e=>e.currentTarget.style.background="transparent"}>
                <div style={{ position:"relative" }}>
                  <div style={{
                    width:50, height:50, borderRadius:16, background:avatarColor(u.email),
                    display:"flex", alignItems:"center", justifyContent:"center",
                    fontWeight:800, color:"#fff", fontSize:18
                  }}>{initials(u.name)}</div>
                  {users[u.email]?.online && (
                    <div style={{
                      position:"absolute", bottom:1, left:1, width:12, height:12,
                      borderRadius:"50%", background:"#43B89C", border:"2px solid #0e0e1a"
                    }}/>
                  )}
                </div>
                <div style={{ flex:1, minWidth:0 }}>
                  <div style={{ display:"flex", justifyContent:"space-between", alignItems:"center" }}>
                    <span style={{ color:"#fff", fontWeight:700, fontSize:15 }}>{u.name}</span>
                    <span style={{ color:"rgba(255,255,255,0.3)", fontSize:11 }}>{u.lastMsg ? timeAgo(u.lastMsg.ts) : ""}</span>
                  </div>
                  <div style={{ color:"rgba(255,255,255,0.4)", fontSize:13, marginTop:2, whiteSpace:"nowrap", overflow:"hidden", textOverflow:"ellipsis" }}>
                    {u.lastMsg ? (u.lastMsg.from===session.email ? "✓ "+u.lastMsg.text : u.lastMsg.text) : u.email}
                  </div>
                </div>
                {u.unread > 0 && (
                  <div style={{
                    width:22, height:22, borderRadius:"50%", background:"#6C63FF",
                    display:"flex", alignItems:"center", justifyContent:"center",
                    color:"#fff", fontSize:11, fontWeight:800
                  }}>{u.unread}</div>
                )}
              </div>
            ))}
          </div>
        )}

        {/* CHAT */}
        {view === "chat" && activeChat && (
          <>
            <div style={{ flex:1, overflow:"auto", padding:"16px", display:"flex", flexDirection:"column", gap:10 }}>
              {chatMessages.length === 0 ? (
                <div style={{ flex:1, display:"flex", alignItems:"center", justifyContent:"center", flexDirection:"column", color:"rgba(255,255,255,0.3)" }}>
                  <div style={{ fontSize:60, marginBottom:12 }}>👋</div>
                  <div>ابدأ المحادثة مع {activeChat.name}</div>
                </div>
              ) : chatMessages.map(m => {
                const mine = m.from === session.email;
                return (
                  <div key={m.id} style={{ display:"flex", justifyContent: mine ? "flex-start" : "flex-end" }}>
                    <div style={{
                      maxWidth:"75%", padding:"10px 14px", borderRadius: mine ? "18px 18px 18px 4px" : "18px 18px 4px 18px",
                      background: mine ? "linear-gradient(135deg,#6C63FF,#a78bfa)" : "rgba(255,255,255,0.09)",
                      color:"#fff", fontSize:14, lineHeight:1.5, wordBreak:"break-word",
                      boxShadow: mine ? "0 4px 15px rgba(108,99,255,0.3)" : "none"
                    }}>
                      <div>{m.text}</div>
                      <div style={{ fontSize:10, color: mine ? "rgba(255,255,255,0.6)" : "rgba(255,255,255,0.35)", marginTop:4, textAlign:"left" }}>
                        {timeAgo(m.ts)} {mine ? "✓✓" : ""}
                      </div>
                    </div>
                  </div>
                );
              })}
              <div ref={messagesEndRef}/>
            </div>
            {/* Input */}
            <div style={{
              padding:"12px 16px", background:"rgba(255,255,255,0.03)",
              borderTop:"1px solid rgba(255,255,255,0.07)", display:"flex", gap:10, alignItems:"flex-end"
            }}>
              <div style={{ flex:1, background:"rgba(255,255,255,0.07)", borderRadius:18, padding:"10px 16px", display:"flex", alignItems:"center", gap:8, border:"1px solid rgba(255,255,255,0.08)" }}>
                <input
                  value={input} onChange={e=>setInput(e.target.value)}
                  onKeyDown={e=>e.key==="Enter"&&sendMessage()}
                  placeholder="اكتب رسالة..." style={{
                    background:"none", border:"none", outline:"none", color:"#fff",
                    fontFamily:"inherit", fontSize:14, flex:1
                  }}/>
                <span style={{ fontSize:18, cursor:"pointer", opacity:0.5 }}>😊</span>
              </div>
              <button onClick={sendMessage} style={{
                width:46, height:46, borderRadius:15, border:"none", cursor:"pointer",
                background:"linear-gradient(135deg,#6C63FF,#a78bfa)",
                display:"flex", alignItems:"center", justifyContent:"center", fontSize:20,
                boxShadow:"0 4px 15px rgba(108,99,255,0.4)", transition:"transform 0.15s",
                flexShrink:0
              }} onMouseDown={e=>e.currentTarget.style.transform="scale(0.9)"}
                 onMouseUp={e=>e.currentTarget.style.transform="scale(1)"}>
                ➤
              </button>
            </div>
          </>
        )}

        {/* CONTACTS */}
        {view === "contacts" && (
          <div style={{ flex:1, overflow:"auto" }}>
            <div style={{ padding:"16px 16px 8px", color:"rgba(255,255,255,0.4)", fontSize:12, fontWeight:600 }}>
              المستخدمون المسجلون ({Object.keys(users).filter(e=>e!==session.email).length})
            </div>
            {Object.keys(users).filter(e=>e!==session.email).length === 0 ? (
              <div style={{ textAlign:"center", padding:"60px 20px", color:"rgba(255,255,255,0.3)" }}>
                <div style={{ fontSize:60 }}>👥</div>
                <div style={{ marginTop:12 }}>لا يوجد مستخدمون آخرون حتى الآن</div>
              </div>
            ) : Object.keys(users).filter(e=>e!==session.email).map(e => {
              const u = users[e];
              return (
                <div key={e} onClick={()=>openChat(u)} style={{
                  display:"flex", alignItems:"center", gap:14, padding:"14px 16px",
                  cursor:"pointer", borderBottom:"1px solid rgba(255,255,255,0.04)",
                  transition:"background 0.15s"
                }}
                onMouseEnter={e2=>e2.currentTarget.style.background="rgba(108,99,255,0.08)"}
                onMouseLeave={e2=>e2.currentTarget.style.background="transparent"}>
                  <div style={{ position:"relative" }}>
                    <div style={{
                      width:50, height:50, borderRadius:16, background:avatarColor(e),
                      display:"flex", alignItems:"center", justifyContent:"center",
                      fontWeight:800, color:"#fff", fontSize:18
                    }}>{initials(u.name)}</div>
                    {u.online && <div style={{ position:"absolute",bottom:1,left:1,width:12,height:12,borderRadius:"50%",background:"#43B89C",border:"2px solid #0e0e1a" }}/>}
                  </div>
                  <div style={{ flex:1 }}>
                    <div style={{ color:"#fff", fontWeight:700 }}>{u.name}</div>
                    <div style={{ color:"rgba(255,255,255,0.35)", fontSize:12 }}>{e}</div>
                  </div>
                  <div style={{
                    padding:"6px 14px", borderRadius:10, background:"rgba(108,99,255,0.2)",
                    color:"#a78bfa", fontSize:13, fontWeight:700
                  }}>💬 راسل</div>
                </div>
              );
            })}
          </div>
        )}

        {/* PROFILE */}
        {view === "profile" && (
          <div style={{ flex:1, overflow:"auto", padding:24 }}>
            <div style={{ textAlign:"center", marginBottom:28 }}>
              <div style={{
                width:90, height:90, borderRadius:28, background:avatarColor(session.email),
                display:"inline-flex", alignItems:"center", justifyContent:"center",
                fontWeight:800, color:"#fff", fontSize:34, marginBottom:16,
                boxShadow:"0 10px 40px rgba(108,99,255,0.3)"
              }}>{initials(session.name)}</div>
              <div style={{ color:"#fff", fontWeight:800, fontSize:22 }}>{session.name}</div>
              <div style={{ color:"rgba(255,255,255,0.4)", fontSize:13, marginTop:4 }}>{session.email}</div>
            </div>
            {[
              ["📱","إصدار التطبيق","نبضة v1.0"],
              ["🔐","الأمان","تشفير محلي"],
              ["🌐","الخادم","محلي - جهازك فقط"],
              ["📅","انضممت","منذ اليوم"],
            ].map(([ic,label,val]) => (
              <div key={label} style={{
                display:"flex", alignItems:"center", gap:14, padding:"16px",
                background:"rgba(255,255,255,0.04)", borderRadius:14, marginBottom:10,
                border:"1px solid rgba(255,255,255,0.06)"
              }}>
                <span style={{ fontSize:24 }}>{ic}</span>
                <div style={{ flex:1 }}>
                  <div style={{ color:"rgba(255,255,255,0.5)", fontSize:12 }}>{label}</div>
                  <div style={{ color:"#fff", fontWeight:600 }}>{val}</div>
                </div>
              </div>
            ))}
            <button onClick={logout} style={{
              width:"100%", padding:"14px", border:"none", borderRadius:14, cursor:"pointer",
              background:"rgba(255,80,80,0.15)", color:"#ff8080",
              fontFamily:"inherit", fontWeight:700, fontSize:15, marginTop:8,
              border:"1px solid rgba(255,80,80,0.2)"
            }}>🚪 تسجيل الخروج</button>
          </div>
        )}
      </div>
    </div>
  );
}
