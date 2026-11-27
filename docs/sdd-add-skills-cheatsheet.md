# Cheatsheet skill SDD + ADD

Tra cứu nhanh mục đích, tham số hợp lệ và điểm dừng của 26 slash command do template sở hữu. Dùng cho Human và Agent khi cần chọn đúng route; mỗi [skill contract](../.claude/skills/) vẫn là nguồn chuẩn khi cần điều kiện chi tiết, evidence hoặc quy trình.

## Quy ước

- `<…>` là giá trị người gọi phải thay thế.
- `[…]` là tham số tùy chọn.
- Một command không có tham số tùy chọn không được tự thêm flag khác.
- Các decision, approval, checkpoint và command xác minh vẫn phải lấy từ artifact/profile đã được duyệt; cheatsheet không nới gate.
- `--team-size` là alias đã deprecated. Không kết hợp với `--project-ownership` hoặc `--agent-execution`; chỉ còn hợp lệ khi cả hai canonical header trong `.sdd/shared_context.md` đều chưa có.

## 1. Bootstrap và vòng đời feature

| Skill | Dùng khi | Tham số hợp lệ | Lưu ý route |
| :--- | :--- | :--- | :--- |
| [`/sdd-init`](../.claude/skills/sdd-init/SKILL.md) | Khởi tạo governance SDD+ADD cho greenfield hoặc repository chưa có canonical governance. | `[--project-name=<name>]` `[--stack=<tech-stack>]` `[--project-ownership=solo\|team]` `[--agent-execution=direct\|orchestrated]` `[--team-size=solo\|team]` | Không reset canonical shared context đã tồn tại. `orchestrated` chỉ dùng khi runtime worker capability đã được quan sát. |
| [`/sdd-adopt`](../.claude/skills/sdd-adopt/SKILL.md) | Adopt vào repository có sẵn; có thể tạo reverse-spec cho module legacy. | `[--stack=<tech-stack>]` `[--reverse-feature=<feature-slug>]` `[--path=<module-path>]` `[--project-ownership=solo\|team]` `[--agent-execution=direct\|orchestrated]` `[--team-size=solo\|team]` | `--reverse-feature` đi cùng `--path`. Không coi behavior quan sát được là business intent đã duyệt. |
| [`/sdd-context`](../.claude/skills/sdd-context/SKILL.md) | Tạo Context lần đầu để chốt intent, glossary, boundary và open-question disposition. | `--feature=<feature-slug>` | Context đã approved cần đổi dùng `/sdd-update --artifact=context`, không chạy lại command này. |
| [`/sdd-spec`](../.claude/skills/sdd-spec/SKILL.md) | Tạo Spec lần đầu từ Context đã approved. | `--feature=<feature-slug>` | Spec đã `APPROVED & LOCKED` cần đổi dùng `/sdd-update --artifact=spec --bump=…`. Clarification-first có thể chặn trước khi draft requirement. |
| [`/sdd-lint`](../.claude/skills/sdd-lint/SKILL.md) | Read-only lint EARS, metadata SemVer/REQ và error-path coverage của Spec. | `--feature=<feature-slug>` | Không tự sửa hoặc approve Spec. |
| [`/sdd-plan`](../.claude/skills/sdd-plan/SKILL.md) | Lập Plan theo Clean Architecture từ Spec đã approved. | `--feature=<feature-slug>` | Cần binding và exact verification command đã approved nếu plan cần adapter/runtime cụ thể. Plan đã approved cần đổi dùng `/sdd-update --artifact=plan`. |
| [`/sdd-tasks`](../.claude/skills/sdd-tasks/SKILL.md) | Phân rã Plan đã approved thành task atomic, owned và verifiable. | `--feature=<feature-slug>` | Cần profile binding, exact command, owner, checkpoint và boundary cho từng task. Task plan đã approved cần đổi dùng `/sdd-update --artifact=tasks`. |
| [`/sdd-review`](../.claude/skills/sdd-review/SKILL.md) | Persist Human Final Review trên một artifact/review có recommendation hợp lệ. | Chọn đúng một: `--target=<repo-relative-path>` **hoặc** `--feature=<feature-slug> --artifact=context\|spec\|plan\|tasks`; kèm `--status=APPROVED\|REVISE\|REJECTED` `--decision=<text>` `--reviewer=<identity>` `--follow-up=<action>` `[--reviewed-at=<ISO-8601-with-timezone>]` | Không tạo quyết định thay Human. Không nhận absolute path, path ngoài repo hoặc `CONSTITUTION.md`. |
| [`/sdd-update`](../.claude/skills/sdd-update/SKILL.md) | Sửa một artifact đã approved, ghi impact và reset review/downstream readiness cần thiết. | `--feature=<feature-slug>` `[--artifact=spec\|context\|plan\|tasks]` `[--bump=patch\|minor\|major]` `--reason=<description>` | `--artifact` mặc định `spec`; `--bump` bắt buộc khi sửa Spec. `major` cần migration và rollback plan. |
| [`/sdd-trace`](../.claude/skills/sdd-trace/SKILL.md) | Read-only truy vết REQ từ Spec qua Plan, Tasks, source, test và contract. | `--feature=<feature-slug>` `[--req=<REQ-XXX>]` `[--diff]` | Không có `--req` sẽ kiểm tra toàn feature. `--diff` phân tích chênh Spec so với code/test hiện tại. |
| [`/sdd-sync`](../.claude/skills/sdd-sync/SKILL.md) | Đồng bộ feature registry hoặc shared contract đã được owner/checkpoint duyệt. | `[--feature=<feature-slug>]` `[--reason=<change-summary>]` | Không có `--feature` sẽ quét toàn feature. `--reason` bắt buộc khi sync một thay đổi đã biết. |
| [`/sdd-template-update`](../.claude/skills/sdd-template-update/SKILL.md) | Kiểm tra template drift hoặc review governance files đã stage bằng update script. | `[--template=<path>]` `--check` **hoặc** `--review` | `--check` chỉ so sánh; `--review` không tự merge. |

## 2. Execution và recovery

| Skill | Dùng khi | Tham số hợp lệ | Lưu ý route |
| :--- | :--- | :--- | :--- |
| [`/add-execute`](../.claude/skills/add-execute/SKILL.md) | Public entry point duy nhất để preflight, cấp execution evidence và thực thi task đã approved. | `--feature=<feature-slug>` cùng đúng một selector: `--task=<T00X>` **hoặc** `--all`; tùy chọn `[--retry]` `[--resume]` `[--strict-checkpoint]` | `--retry` và `--resume` loại trừ nhau, chỉ đi với `--task`; không dùng với `--all`. Không nhận ownership/execution override hay dispatch token. |
| [`/sdd-layer-edit`](../.claude/skills/sdd-layer-edit/SKILL.md) | Chuẩn bị proposal thay đổi xuyên Domain, Usecase, Interface, Infra từ scope locked. | `--feature=<feature-slug>` `--action=add\|modify\|refactor` `--target=<name>` | Chỉ tạo proposal; không phải write/execution path. Thực thi tiếp bằng `/add-execute` của task đã approved. |
| [`/sdd-handoff`](../.claude/skills/sdd-handoff/SKILL.md) | Persist trạng thái feature bị gián đoạn cho session sau. | `[--feature=<feature-slug>]` | Không có `--feature` sẽ tìm feature active. Không cấp execution grant. |
| [`/sdd-resume`](../.claude/skills/sdd-resume/SKILL.md) | Đọc lại persisted state và đề xuất route eligible trong session mới. | `[--feature=<feature-slug>]` | Không có `--feature` sẽ tìm `TASKS.md` có task `[/]` hoặc task `[ ]` đầu tiên. Không được reuse grant đã consumed. |

## 3. Governance và thay đổi kiến trúc

| Skill | Dùng khi | Tham số hợp lệ | Lưu ý route |
| :--- | :--- | :--- | :--- |
| [`/sdd-agents-edit`](../.claude/skills/sdd-agents-edit/SKILL.md) | Đề xuất sửa một bounded section trong `AGENTS.md`. | `[--section=identity\|scope\|tool-permissions\|security\|communication\|error-handling\|escalation\|changelog]` `--reason=<reason>` | Không dùng cho source/feature behavior, Constitution Layer 1/2 hoặc shortcut quyền execution. |
| [`/sdd-claude-edit`](../.claude/skills/sdd-claude-edit/SKILL.md) | Đề xuất cập nhật project memory trong `CLAUDE.md` theo evidence/profile đã approved. | `[--section=<section-name>]` `--reason=<reason>` | Không dùng để tự chọn stack, sửa source/feature hoặc bỏ review. |
| [`/sdd-rfc`](../.claude/skills/sdd-rfc/SKILL.md) | Đề xuất hoặc được ủy quyền duyệt thay đổi Constitution Layer 1/2 hay kiến trúc lớn. | `--title=<short-title>` **hoặc** `--approve=<rfc-number>` | `--approve` chỉ dành cho Tech Lead/Human Director có thẩm quyền persisted. |

## 4. Audit kỹ thuật và validation delivery

| Skill | Dùng khi | Tham số hợp lệ | Lưu ý route |
| :--- | :--- | :--- | :--- |
| [`/sdd-audit`](../.claude/skills/sdd-audit/SKILL.md) | Read-only audit Constitution, Clean Architecture, EARS trace và binding trước delivery. | `[--feature=<feature-slug>]` | Không có `--feature` sẽ audit toàn repository. Không tự remediation. |
| [`/api-security-auditor`](../.claude/skills/api-security-auditor/SKILL.md) | Read-only audit một HTTP boundary/controller/adapter hoặc toàn feature theo OWASP. | Chọn target `--file=<path>` **hoặc** `--feature=<slug>`; `[--owasp=A01..A10]` | Adapter-specific conclusion cần Architecture Profile binding đã approved. |
| [`/error-handler-pattern`](../.claude/skills/error-handler-pattern/SKILL.md) | Audit hoặc lập proposal error taxonomy/mapping theo profile. | Chọn target `--file=<path>` **hoặc** `--feature=<slug>`; `--mode=audit\|scaffold` | Cả `audit` và `scaffold` đều read-only; `scaffold` không tạo file. |
| [`/sql-performance-tuner`](../.claude/skills/sql-performance-tuner/SKILL.md) | Audit persistence performance và đề xuất remediation/index có evidence DB binding. | Chọn target `--file=<path>` **hoặc** `--query=<sql>`; `--mode=audit\|fix\|index` | `--file` phải thuộc `src/infra/`. Mọi mode read-only; không ghi SQL/migration/schema. |
| [`/git-validate`](../.claude/skills/git-validate/SKILL.md) | Chạy fail-closed validation trước commit hoặc remote delivery. | `--scope=commit\|pr` `[--feature=<feature-slug>]` `[--base=<branch>]` `[--head=<branch>]` `[--strict]` `[--project-ownership=solo\|team]` `[--team-size=solo\|team]` | `--base`/`--head` dành cho `pr`; team PR bắt buộc `--strict`. Read-only, không auto-fix. |
| [`/git-commit`](../.claude/skills/git-commit/SKILL.md) | Stage và tạo local commit sau validation `READY` và xác nhận của Human. | `[--message=<message>]` `[--type=feat\|fix\|perf\|docs\|test\|refactor\|chore\|build\|ci]` `[--scope=<scope>]` `[--feature=<feature-slug>]` `[--files=<path,...>]` `[--project-ownership=solo\|team]` `[--team-size=solo\|team]` | Không có `--files` phải hiển thị scope và chờ xác nhận trước stage. Không push. |
| [`/git-pr`](../.claude/skills/git-pr/SKILL.md) | Chuẩn bị remote delivery: solo nhận push instruction; team tạo PR sau Human confirmation. | `[--base=<branch>]` `[--head=<branch>]` `[--feature=<feature-slug>]` `[--draft]` `[--issue=<id>]` `[--project-ownership=solo\|team]` `[--team-size=solo\|team]` | `--draft` và `--issue` chỉ cho team. Không push, merge, force-push hay tự tạo PR không có xác nhận. |

## 5. Route tối thiểu theo tình huống

| Tình huống | Route |
| :--- | :--- |
| Repository mới | `/sdd-init` → Human review → `/sdd-context --feature=<slug>` |
| Repository có source | `/sdd-adopt` → Human review → Follow-up đã persisted |
| Feature mới | `/sdd-context` → review → `/sdd-spec` → `/sdd-lint` → review/lock → `/sdd-plan` → review → `/sdd-tasks` → review → `/add-execute` |
| Requirement hoặc contract đổi | `/sdd-update` → review → trace/sync theo Change Impact Record |
| Session gián đoạn | `/sdd-handoff` → `/sdd-resume` → eligible `/add-execute` route |
| Trước local commit | `/git-validate --scope=commit` → `/git-commit` |
| Team remote delivery | Human push → `/git-validate --scope=pr --strict` → `/git-pr` sau xác nhận nội dung |

## Nguồn chuẩn và giới hạn

- [Skill contracts](../.claude/skills/) sở hữu cú pháp, precondition, evidence, stop condition và completion output của từng command.
- [Architecture Profile](../.sdd/architecture-profile.md) sở hữu technology binding và exact verification command.
- [AI Review Protocol](../.claude/skills/_shared/ai-review-protocol.md) sở hữu Human Final Review, Methodology Profile, Shadow Plan, Execution/Action Record.
- [Tra cứu theo tình huống](./sdd-add-field-guide.md) phù hợp khi biết tình huống nhưng chưa biết route.

Không dùng cheatsheet để bypass Human review, Architecture Profile, exact command hoặc checkpoint.
