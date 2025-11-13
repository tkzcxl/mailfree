# SQL 性能优化实现检查清单

## 快速参考

**总问题数:** 12  
**高优先级:** 7  
**中等优先级:** 5  
**预期性能提升:** 30-100倍（取决于实现范围）

---

## Phase 1: 快速胜利（1周内）- 预期性能提升 30-50%

### ✅ P1.1: 修复 DELETE 验证（高收益）

**文件:** `src/apiHandlers.js`  
**位置:** 第910-944行 (邮件删除), 第946-982行 (批量删除), 第790-821行 (邮箱删除)

**当前代码:**
```javascript
// 3次查询：COUNT before + DELETE + COUNT after
const existsResult = await db.prepare(`SELECT COUNT(*) as count FROM messages WHERE id = ?`).bind(emailId).all();
const existsBefore = existsResult.results[0]?.count || 0;
await db.prepare(`DELETE FROM messages WHERE id = ?`).bind(emailId).run();
const existsAfterResult = await db.prepare(`SELECT COUNT(*) as count FROM messages WHERE id = ?`).bind(emailId).all();
```

**改为:**
```javascript
// 1次查询：使用受影响行数
const result = await db.prepare(`DELETE FROM messages WHERE id = ?`).bind(emailId).run();
const deleted = result?.meta?.changes > 0;
```

**预期效果:** 66% 查询减少  
**优先级:** 🔴 **立即 (今天)**  
**难度:** ⭐ 非常简单  
**时间估计:** 10-15 分钟  

**检查项:**
- [ ] 修改 `/api/email/{id}` DELETE 处理
- [ ] 修改 `/api/emails` DELETE 处理  
- [ ] 修改 `/api/mailboxes` DELETE 处理
- [ ] 测试删除功能正常
- [ ] 验证返回格式一致

---

### ✅ P1.2: 移除 datetime() 函数（低风险）

**文件:** `src/apiHandlers.js`  
**位置:** 第358行

**当前代码:**
```javascript
ORDER BY datetime(created_at) DESC
```

**改为:**
```javascript
ORDER BY created_at DESC
```

**预期效果:** 5-10% 查询性能提升  
**优先级:** 🟡 **高**  
**难度:** ⭐ 非常简单  
**时间估计:** 5-10 分钟  

**检查项:**
- [ ] 修改发件邮件列表查询
- [ ] 验证排序结果一致
- [ ] 测试性能改进

---

### ✅ P1.3: 消除权限检查重复查询（中等风险）

**文件:** `src/apiHandlers.js`  
**位置:** 第401-404行 和 第448-451行

**当前代码:** 发送权限检查在 `/api/send` 和 `/api/send/batch` 中重复

**改为:** 提取为公共函数，添加缓存

**代码模板:**
```javascript
// 权限检查缓存
const permissionCache = new Map();
const CACHE_TTL = 5 * 60 * 1000;

async function checkSendPermissionCached(db, userId) {
  const cached = permissionCache.get(userId);
  if (cached && Date.now() - cached.ts < CACHE_TTL) {
    return cached.allowed;
  }
  
  const { results } = await db.prepare('SELECT can_send FROM users WHERE id = ?')
    .bind(userId).all();
  const allowed = results?.[0]?.can_send ? 1 : 0;
  
  permissionCache.set(userId, { allowed, ts: Date.now() });
  return allowed;
}

// 权限更新时清缓存
async function updateUserCanSend(db, userId, canSend) {
  await db.prepare('UPDATE users SET can_send = ? WHERE id = ?')
    .bind(canSend, userId).run();
  permissionCache.delete(userId);  // 清缓存
}
```

**预期效果:** 消除大部分权限查询（缓存命中率 > 95%）  
**优先级:** 🟡 **高**  
**难度:** ⭐⭐ 简单  
**时间估计:** 15-20 分钟  

**检查项:**
- [ ] 创建 permissionCache Map
- [ ] 修改 /api/send 使用缓存
- [ ] 修改 /api/send/batch 使用缓存
- [ ] 在 updateUser 时清缓存
- [ ] 测试权限检查正常
- [ ] 测试权限修改后立即生效

---

## Phase 2: 中等优先级优化（2周内）- 预期性能提升 20-40%

### ✅ P2.1: 优化 getOrCreateMailboxId（高收益）

**文件:** `src/database.js`  
**位置:** 第102-125行

**当前代码:** 3-4 次往返

**改为:** 使用 ON CONFLICT 和 RETURNING（1-2次往返）

**代码模板:**
```javascript
export async function getOrCreateMailboxId(db, address) {
  const normalized = String(address || '').trim().toLowerCase();
  if (!normalized) throw new Error('无效的邮箱地址');
  
  const at = normalized.indexOf('@');
  if (at <= 0 || at >= normalized.length - 1) {
    throw new Error('无效的邮箱地址');
  }
  const local_part = normalized.slice(0, at);
  const domain = normalized.slice(at + 1);
  
  try {
    // 尝试使用 ON CONFLICT RETURNING
    const res = await db.prepare(`
      INSERT INTO mailboxes (address, local_part, domain, password_hash, last_accessed_at)
      VALUES (?, ?, ?, NULL, CURRENT_TIMESTAMP)
      ON CONFLICT(address) DO UPDATE SET last_accessed_at = CURRENT_TIMESTAMP
      RETURNING id
    `).bind(normalized, local_part, domain).all();
    
    if (res.results?.[0]?.id) return res.results[0].id;
  } catch (_) {
    // 降级处理
  }
  
  // 降级：标准的 insert or ignore + select
  const existing = await db.prepare('SELECT id FROM mailboxes WHERE address = ?')
    .bind(normalized).all();
  
  if (existing.results?.length > 0) {
    await db.prepare('UPDATE mailboxes SET last_accessed_at = CURRENT_TIMESTAMP WHERE address = ?')
      .bind(normalized).run();
    return existing.results[0].id;
  }
  
  await db.prepare(
    'INSERT INTO mailboxes (address, local_part, domain, password_hash, last_accessed_at) VALUES (?, ?, ?, NULL, CURRENT_TIMESTAMP)'
  ).bind(normalized, local_part, domain).run();
  
  const created = await db.prepare('SELECT id FROM mailboxes WHERE address = ?')
    .bind(normalized).all();
  return created.results[0].id;
}
```

**预期效果:** 50-75% 往返减少  
**优先级:** 🔴 **立即**  
**难度:** ⭐⭐ 简单-中等  
**时间估计:** 20-30 分钟  

**检查项:**
- [ ] 修改函数使用 ON CONFLICT
- [ ] 测试新邮箱创建
- [ ] 测试现有邮箱访问
- [ ] 验证 last_accessed_at 更新
- [ ] 性能测试 (1000次调用对比)
- [ ] 文档化降级逻辑

---

### ✅ P2.2: 优化 toggleMailboxPin（中等收益）

**文件:** `src/database.js`  
**位置:** 第148-176行

**当前代码:** 3-4 次往返

**改为:** 合并为 2 次往返

**代码模板:**
```javascript
export async function toggleMailboxPin(db, address, userId) {
  const normalized = String(address || '').trim().toLowerCase();
  if (!normalized) throw new Error('无效的邮箱地址');
  
  const uid = Number(userId || 0);
  if (!uid) throw new Error('未登录');

  // 第1次：单一查询获取邮箱ID和当前置顶状态
  const res = await db.prepare(`
    SELECT m.id as mailbox_id, COALESCE(um.is_pinned, 0) as current_pin
    FROM mailboxes m
    LEFT JOIN user_mailboxes um ON um.mailbox_id = m.id AND um.user_id = ?
    WHERE m.address = ?
  `).bind(uid, normalized).all();
  
  if (!res.results?.length) {
    throw new Error('邮箱不存在');
  }
  
  const { mailbox_id, current_pin } = res.results[0];
  const newPin = current_pin ? 0 : 1;
  
  // 第2次：原子操作更新/插入
  await db.prepare(`
    INSERT INTO user_mailboxes (user_id, mailbox_id, is_pinned)
    VALUES (?, ?, ?)
    ON CONFLICT(user_id, mailbox_id) DO UPDATE SET is_pinned = ?
  `).bind(uid, mailbox_id, newPin, newPin).run();
  
  return { is_pinned: newPin };
}
```

**预期效果:** 50% 往返减少  
**优先级:** 🟡 **高**  
**难度:** ⭐⭐ 简单-中等  
**时间估计:** 15-25 分钟  

**检查项:**
- [ ] 修改函数实现
- [ ] 测试置顶功能
- [ ] 测试取消置顶
- [ ] 测试新邮箱置顶（自动创建关系）
- [ ] 验证性能改进

---

### ✅ P2.3: 优化 LIKE 查询（高潜力）

**文件:** `src/apiHandlers.js`  
**位置:** 第656-681行（严格管理员搜索）和 第672-682行（普通用户搜索）

**当前代码:**
```javascript
WHERE (? = '' OR LOWER(m.address) LIKE LOWER(?))
```

**改为（方案1 - 推荐）：前缀查询**
```javascript
// 无搜索词
if (!q) {
  // 返回全部
} else {
  // 使用范围查询而不是LIKE
  WHERE m.address >= ? AND m.address < ?
}
```

**代码模板:**
```javascript
// 优化后的邮箱搜索
async function searchMailboxes(db, userId, query, limit, offset, isAdmin = false) {
  const q = String(query || '').trim().toLowerCase();
  
  if (isAdmin) {
    if (!q) {
      // 不搜索：返回全部
      const { results } = await db.prepare(`
        SELECT m.address, m.created_at, COALESCE(um.is_pinned, 0) AS is_pinned,
               CASE WHEN (m.password_hash IS NULL OR m.password_hash = '') THEN 1 ELSE 0 END AS password_is_default,
               COALESCE(m.can_login, 0) AS can_login
        FROM mailboxes m
        LEFT JOIN user_mailboxes um ON um.mailbox_id = m.id AND um.user_id = ?
        ORDER BY um.is_pinned DESC, m.created_at DESC
        LIMIT ? OFFSET ?
      `).bind(userId || 0, limit, offset).all();
      return results || [];
    } else {
      // 使用范围查询
      const { results } = await db.prepare(`
        SELECT m.address, m.created_at, COALESCE(um.is_pinned, 0) AS is_pinned,
               CASE WHEN (m.password_hash IS NULL OR m.password_hash = '') THEN 1 ELSE 0 END AS password_is_default,
               COALESCE(m.can_login, 0) AS can_login
        FROM mailboxes m
        LEFT JOIN user_mailboxes um ON um.mailbox_id = m.id AND um.user_id = ?
        WHERE m.address >= ? AND m.address < ?
        ORDER BY um.is_pinned DESC, m.created_at DESC
        LIMIT ? OFFSET ?
      `).bind(userId || 0, q, q + '\uffff', limit, offset).all();
      return results || [];
    }
  }
  // ... 非管理员搜索类似 ...
}
```

**预期效果:** 10-100倍性能提升（大表上）  
**优先级:** 🔴 **立即**  
**难度:** ⭐⭐ 简单-中等  
**时间估计:** 20-30 分钟  

**检查项:**
- [ ] 修改严格管理员搜索
- [ ] 修改普通用户搜索
- [ ] 测试无搜索词情况
- [ ] 测试搜索词过滤
- [ ] 性能测试（1000+邮箱）
- [ ] 测试排序结果一致

---

## Phase 3: 长期优化（3-4周）- 预期性能提升 50-100倍

### ⏳ P3.1: 实现全文搜索 FTS5（可选）

**文件:** `src/database.js`

**难度:** ⭐⭐⭐ 中等  
**时间估计:** 2-3 小时  

**代码模板:**
```javascript
export async function setupMailboxesFTS(db) {
  try {
    // 创建虚拟表
    await db.exec(`
      CREATE VIRTUAL TABLE IF NOT EXISTS mailboxes_fts USING fts5(
        address,
        content=mailboxes,
        content_rowid=id
      )
    `);
    
    // 创建触发器
    await db.exec(`
      CREATE TRIGGER IF NOT EXISTS mailboxes_fts_insert AFTER INSERT ON mailboxes BEGIN
        INSERT INTO mailboxes_fts(rowid, address) VALUES (new.id, new.address);
      END
    `);
    
    // 初始化
    const count = await db.prepare('SELECT COUNT(*) as c FROM mailboxes_fts').all();
    if ((count.results?.[0]?.c || 0) === 0) {
      await db.exec(`
        INSERT INTO mailboxes_fts(rowid, address)
        SELECT id, address FROM mailboxes
      `);
    }
  } catch (e) {
    console.warn('FTS初始化:', e);
  }
}

async function searchMailboxesFTS(db, userId, query, limit, offset) {
  const q = String(query || '').trim();
  
  if (!q) {
    // 不搜索时的普通查询...
  }
  
  // 使用FTS
  const { results } = await db.prepare(`
    SELECT m.address, m.created_at, COALESCE(um.is_pinned, 0) AS is_pinned
    FROM mailboxes m
    LEFT JOIN user_mailboxes um ON um.mailbox_id = m.id AND um.user_id = ?
    WHERE m.id IN (
      SELECT rowid FROM mailboxes_fts WHERE address MATCH ?
    )
    ORDER BY um.is_pinned DESC, m.created_at DESC
    LIMIT ? OFFSET ?
  `).bind(userId || 0, `${q}*`, limit, offset).all();
  
  return results || [];
}
```

**检查项:**
- [ ] 创建FTS虚拟表
- [ ] 创建INSERT/DELETE触发器
- [ ] 初始化FTS数据
- [ ] 修改搜索函数使用FTS
- [ ] 性能基准测试
- [ ] 文档更新

---

### ⏳ P3.2: 添加邮箱ID缓存（可选）

**难度:** ⭐⭐ 简单  
**时间估计:** 30-45 分钟  

**代码:**
```javascript
const mailboxIdCache = new Map();
const CACHE_TTL = 5 * 60 * 1000;

export async function getOrCreateMailboxIdCached(db, address) {
  const normalized = String(address || '').trim().toLowerCase();
  
  const cached = mailboxIdCache.get(normalized);
  if (cached && Date.now() - cached.ts < CACHE_TTL) {
    return cached.id;
  }
  
  const id = await getOrCreateMailboxId(db, address);
  
  mailboxIdCache.set(normalized, { id, ts: Date.now() });
  return id;
}

// 缓存清理
setInterval(() => {
  const now = Date.now();
  for (const [key, value] of mailboxIdCache.entries()) {
    if (now - value.ts > CACHE_TTL) {
      mailboxIdCache.delete(key);
    }
  }
}, 60 * 1000);
```

**检查项:**
- [ ] 添加缓存Map
- [ ] 修改函数使用缓存
- [ ] 添加缓存清理
- [ ] 性能测试

---

## 性能基准测试步骤

### 基准测试 1: 邮箱创建

```bash
# 测试脚本（在开发环境中运行）
node -e "
const db = require('./src/database.js');

// 运行1000次邮箱创建
console.time('优化前');
for (let i = 0; i < 1000; i++) {
  await db.getOrCreateMailboxId(dbConn, \`test\${i}@example.com\`);
}
console.timeEnd('优化前');

// 应该看到从 ~5-8 秒降低到 ~2-3 秒
"
```

### 基准测试 2: 邮箱搜索

```bash
# 创建测试数据（1000个邮箱）
# 运行搜索1000次
# 记录响应时间
```

---

## 验收标准

### Phase 1 完成标准（本周）
- [ ] DELETE 验证查询减少 66%
- [ ] datetime() 函数移除
- [ ] 权限检查缓存实现
- [ ] 所有测试通过
- [ ] 性能提升 20-30%

### Phase 2 完成标准（2周）
- [ ] getOrCreateMailboxId 优化完成
- [ ] toggleMailboxPin 优化完成
- [ ] LIKE 查询优化完成
- [ ] 性能提升 50-75%
- [ ] 无回归缺陷

### Phase 3 完成标准（4周）
- [ ] FTS实现（可选）
- [ ] 缓存策略完整
- [ ] 性能提升 100-200%
- [ ] 监控指标完善

---

## 监控指标定义

### 关键性能指标 (KPI)

1. **数据库查询计数**
   - 目标: 减少 40% (Phase 1), 70% (Phase 2), 90% (Phase 3)
   - 测量: 每个请求的查询次数
   - 告警: > 10 次查询/请求

2. **平均响应时间**
   - 目标: < 200ms (全局), < 50ms (API)
   - 测量: 请求端到端时间
   - 告警: > 500ms

3. **数据库连接使用率**
   - 目标: < 50% 峰值
   - 测量: 活跃连接数 / 最大连接数
   - 告警: > 70%

4. **缓存命中率**
   - 目标: > 80%
   - 测量: (缓存命中数) / (缓存请求数)
   - 告警: < 50%

---

## 回滚计划

如果优化导致问题：

1. **快速回滚**
   ```bash
   git revert <commit-hash>
   ```

2. **部分回滚**
   - 临时禁用缓存: 注释 cache 检查
   - 恢复原查询: 切换回原SQL语句

3. **数据一致性检查**
   ```sql
   -- 验证邮箱数据完整性
   SELECT COUNT(*) as total FROM mailboxes;
   SELECT COUNT(*) as orphaned FROM messages WHERE mailbox_id NOT IN (SELECT id FROM mailboxes);
   
   -- 验证用户关联完整性
   SELECT COUNT(*) as orphaned FROM user_mailboxes WHERE user_id NOT IN (SELECT id FROM users);
   ```

---

## 相关文档

- **主报告:** `SQL_PERFORMANCE_ANALYSIS_REPORT.md`
- **代码示例:** `OPTIMIZATION_CODE_EXAMPLES.md`
- **本文件:** `PERFORMANCE_OPTIMIZATION_CHECKLIST.md`

---

## 实施时间表

| 周次 | 阶段 | 任务 | 负责人 | 状态 |
|-----|------|------|--------|------|
| Week 1 | Phase 1 | DELETE验证, datetime, 权限缓存 | - | ⏳ |
| Week 2 | Phase 2 | getOrCreateMailboxId, toggleMailboxPin | - | ⏳ |
| Week 3 | Phase 2 | LIKE查询优化, 测试验证 | - | ⏳ |
| Week 4 | Phase 3 | FTS实现 (可选), 监控完善 | - | ⏳ |

---

## 常见问题 (FAQ)

### Q: 这些优化会影响现有功能吗?
A: 不会。所有优化都是向后兼容的，只改变实现方式，不改变外部行为。

### Q: 需要迁移数据吗?
A: 不需要。除了 Phase 3 中可选的全文搜索，其他优化不需要数据迁移。

### Q: 优化需要停机吗?
A: 不需要。所有优化都可以在线滚动部署。

### Q: 会增加代码复杂度吗?
A: 轻微增加。主要是缓存逻辑，整体复杂度可控。

### Q: SQLite 版本兼容性?
A: ON CONFLICT 需要 SQLite 3.24.0+，RETURNING 需要 3.35.0+。Cloudflare D1 支持。

---

**最后更新:** 2024年
**下一次审查:** 实施第一阶段后
