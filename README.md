{
  "name": "tanstack_start_ts",
  "private": true,
  "sideEffects": false,
  "type": "module",
  "scripts": {
    "dev": "vite dev",
    "build": "vite build",
    "build:dev": "vite build --mode development",
    "preview": "vite preview",
    "lint": "eslint .",
    "format": "prettier --write .",
    "test": "vitest run",
    "test:watch": "vitest"
  },
  "overrides": {
    "rolldown": "1.2.1"
  },
  "dependencies": {
    "@hookform/resolvers": "^5.2.2",
    "@lovable.dev/cloud-auth-js": "^1.1.2",
    "@radix-ui/react-accordion": "^1.2.12",
    "@radix-ui/react-alert-dialog": "^1.1.15",
    "@radix-ui/react-aspect-ratio": "^1.1.8",
    "@radix-ui/react-avatar": "^1.1.11",
    "@radix-ui/react-checkbox": "^1.3.3",
    "@radix-ui/react-collapsible": "^1.1.12",
    "@radix-ui/react-context-menu": "^2.2.16",
    "@radix-ui/react-dialog": "^1.1.15",
    "@radix-ui/react-dropdown-menu": "^2.1.16",
    "@radix-ui/react-hover-card": "^1.1.15",
    "@radix-ui/react-label": "^2.1.8",
    "@radix-ui/react-menubar": "^1.1.16",
    "@radix-ui/react-navigation-menu": "^1.2.14",
    "@radix-ui/react-popover": "^1.1.15",
    "@radix-ui/react-progress": "^1.1.8",
    "@radix-ui/react-radio-group": "^1.3.8",
    "@radix-ui/react-scroll-area": "^1.2.10",
    "@radix-ui/react-select": "^2.2.6",
    "@radix-ui/react-separator": "^1.1.8",
    "@radix-ui/react-slider": "^1.3.6",
    "@radix-ui/react-slot": "^1.2.4",
    "@radix-ui/react-switch": "^1.2.6",
    "@radix-ui/react-tabs": "^1.1.13",
    "@radix-ui/react-toggle": "^1.1.10",
    "@radix-ui/react-toggle-group": "^1.1.11",
    "@radix-ui/react-tooltip": "^1.2.8",
    "@supabase/supabase-js": "^2.119.0",
    "@tailwindcss/vite": "^4.2.1",
    "@tanstack/react-query": "^5.101.1",
    "@tanstack/react-router": "1.170.41",
    "@tanstack/react-start": "1.168.60",
    "@tanstack/router-plugin": "1.168.42",
    "class-variance-authority": "^0.7.1",
    "clsx": "^2.1.1",
    "cmdk": "^1.1.1",
    "date-fns": "^4.1.0",
    "embla-carousel-react": "^8.6.0",
    "input-otp": "^1.4.2",
    "lucide-react": "^0.575.0",
    "react": "^19.2.0",
    "react-day-picker": "^9.14.0",
    "react-dom": "^19.2.0",
    "react-hook-form": "^7.71.2",
    "react-resizable-panels": "^4.6.5",
    "recharts": "^2.15.4",
    "sonner": "^2.0.7",
    "tailwind-merge": "^3.5.0",
    "tailwindcss": "^4.2.1",
    "tw-animate-css": "^1.3.4",
    "vaul": "^1.1.2",
    "vite-tsconfig-paths": "^6.0.2",
    "zod": "^3.25.76"
  },
  "devDependencies": {
    "@eslint/js": "^9.32.0",
    "@lovable.dev/vite-tanstack-config": "2.28.0",
    "@testing-library/jest-dom": "^6.6.0",
    "@testing-library/react": "^16.0.0",
    "@types/node": "^22.16.5",
    "@types/react": "^19.2.0",
    "@types/react-dom": "^19.2.0",
    "@vitejs/plugin-react": "^5.2.0",
    "drizzle-kit": "0.x",
    "drizzle-orm": "0.x",
    "eslint": "^9.32.0",
    "eslint-config-prettier": "^10.1.1",
    "eslint-plugin-prettier": "^5.2.6",
    "eslint-plugin-react-hooks": "^5.2.0",
    "eslint-plugin-react-refresh": "^0.4.20",
    "globals": "^15.15.0",
    "jsdom": "^20.0.3",
    "nitro": "3.0.260603-beta",
    "postgres": "^4.1.0",
    "prettier": "^3.7.3",
    "typescript": "^5.8.3",
    "typescript-eslint": "^8.56.1",
    "vite": "8.1.5",
    "vite-plugin-pwa": "^2.0.0",
    "vitest": "^4.1.10"
  }
}
import { QueryClient } from "@tanstack/react-query";
import { createRouter } from "@tanstack/react-router";
import { routeTree } from "./routeTree.gen";

export const getRouter = () => {
  // One client per request: a module-level QueryClient leaks cached data between SSR requests.
  const queryClient = new QueryClient();

  const router = createRouter({
    routeTree,
    context: { queryClient },
    scrollRestoration: true,
    // Lets Query own freshness; set caching defaults on the QueryClient, not the router.
    defaultPreloadStaleTime: 0,
  });

  return router;
};
import { useCallback, useEffect, useState } from "react";
import { supabase } from "@/integrations/supabase/client";

export type AccessLevel = "visualizador" | "operador" | "admin";
export type AccessStatus = "ativo" | "suspenso" | "revogado";
export interface AccessRow { id: string; projectId: string; email: string; userId: string | null; level: AccessLevel; status: AccessStatus; createdAt: string }

export const LEVEL_LABEL: Record<AccessLevel, string> = { visualizador: "Visualizador", operador: "Operador", admin: "Administrador do Projeto" };
export const LEVEL_DESC: Record<AccessLevel, string> = {
  visualizador: "Pode apenas abrir e visualizar o projeto remotamente.",
  operador: "Pode operar e interagir com o sistema.",
  admin: "Pode gerenciar acessos e editar configurações do projeto.",
};
export const STATUS_ACCESS_LABEL: Record<AccessStatus, string> = { ativo: "Ativo", suspenso: "Suspenso", revogado: "Revogado" };

export type MyRole = "owner" | AccessLevel;

export function useAccess() {
  const [rows, setRows] = useState<AccessRow[]>([]);
  const [me, setMe] = useState<{ id: string; email: string } | null>(null);
  const [ready, setReady] = useState(false);
  const [isSuper, setIsSuper] = useState(false);

  const load = useCallback(async () => {
    const { data: u } = await supabase.auth.getUser();
    if (u.user) {
      setMe({ id: u.user.id, email: (u.user.email ?? "").toLowerCase() });
      const { data: sa } = await supabase.rpc("has_role", { _user_id: u.user.id, _role: "super_admin" });
      setIsSuper(!!sa);
    }
    const { data } = await supabase.from("project_access").select("*").order("created_at", { ascending: false });
    setRows((data ?? []).map((r) => ({ id: r.id, projectId: r.project_id, email: r.user_email ?? "", userId: r.user_id, level: r.nivel_acesso as AccessLevel, status: r.status as AccessStatus, createdAt: r.created_at })));
    setReady(true);
  }, []);
  useEffect(() => { void load(); }, [load]);

  const invite = useCallback(async (projectId: string, email: string, level: AccessLevel) => {
    const e = email.trim().toLowerCase();
    if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(e) || e.length > 255) return "E-mail inválido.";
    if (me && e === me.email) return "Você já tem acesso a este projeto.";
    const existing = rows.find((r) => r.projectId === projectId && r.email === e);
    const { error } = existing
      ? await supabase.from("project_access").update({ nivel_acesso: level, status: "ativo" }).eq("id", existing.id)
      : await supabase.from("project_access").insert({ project_id: projectId, user_email: e, nivel_acesso: level });
    if (error) return error.message.includes("administrador") ? "Somente o proprietário pode conceder nível administrador." : "Não foi possível conceder o acesso.";
    await load();
    return null;
  }, [rows, me, load]);

  const update = useCallback(async (id: string, d: { level?: AccessLevel; status?: AccessStatus }) => {
    setRows((rs) => rs.map((r) => (r.id === id ? { ...r, ...d } : r)));
    const { error } = await supabase.from("project_access").update({ ...(d.level ? { nivel_acesso: d.level } : {}), ...(d.status ? { status: d.status } : {}) }).eq("id", id);
    if (error) { await load(); return "Ação não permitida."; }
    return null;
  }, [load]);

  const revoke = useCallback(async (id: string) => {
    setRows((rs) => rs.filter((r) => r.id !== id));
    const { error } = await supabase.from("project_access").delete().eq("id", id);
    if (error) { await load(); return "Não foi possível revogar."; }
    return null;
  }, [load]);

  const roleFor = useCallback((p: { id: string; ownerId?: string | undefined }): MyRole | null => {
    if (!me) return null;
    if (p.ownerId === me.id || isSuper) return "owner";
    const r = rows.find((x) => x.projectId === p.id && x.status === "ativo" && (x.userId === me.id || x.email === me.email));
    return r?.level ?? null;
  }, [me, rows, isSuper]);

  const sharesFor = useCallback((projectId: string) => rows.filter((r) => r.projectId === projectId && (!me || r.email !== me.email)), [rows, me]);

  return { rows, me, ready, isSuper, invite, update, revoke, roleFor, sharesFor, reload: load };
}

export const canManage = (r: MyRole | null) => r === "owner" || r === "admin";
import { Users, UserCheck, Eye, Wrench, ShieldCheck } from "lucide-react";
import type { MyRole } from "@/lib/access";

export function RoleBadge({ role }: { role: MyRole | null }) {
  if (!role || role === "owner") return null;
  const m = { visualizador: { i: Eye, t: "Visualizador" }, operador: { i: Wrench, t: "Operador" }, admin: { i: ShieldCheck, t: "Admin" } }[role];
  return <span className="inline-flex items-center gap-1 rounded border border-info/40 bg-info/15 px-1.5 py-0.5 font-mono text-[10px] uppercase tracking-wider text-info"><m.i size={10} />Convidado · {m.t}</span>;
}

export function ShareBadge({ active, suspended }: { active: number; suspended: number }) {
  if (!active && !suspended) return null;
  return (
    <span className="inline-flex items-center gap-1.5 font-mono text-[10px] text-muted-foreground" title={`${active} ativo(s), ${suspended} suspenso(s)`}>
      {active > 0 && <span className="inline-flex items-center gap-1 text-primary"><Users size={11} />{active}</span>}
      {suspended > 0 && <span className="inline-flex items-center gap-1 text-warning"><UserCheck size={11} />{suspended} susp.</span>}
    </span>
  );
}
import * as React from "react";
import * as AccordionPrimitive from "@radix-ui/react-accordion";
import { ChevronDown } from "lucide-react";

import { cn } from "@/lib/utils";

const Accordion = AccordionPrimitive.Root;

const AccordionItem = React.forwardRef<
  React.ElementRef<typeof AccordionPrimitive.Item>,
  React.ComponentPropsWithoutRef<typeof AccordionPrimitive.Item>
>(({ className, ...props }, ref) => (
  <AccordionPrimitive.Item ref={ref} className={cn("border-b", className)} {...props} />
));
AccordionItem.displayName = "AccordionItem";

const AccordionTrigger = React.forwardRef<
  React.ElementRef<typeof AccordionPrimitive.Trigger>,
  React.ComponentPropsWithoutRef<typeof AccordionPrimitive.Trigger>
>(({ className, children, ...props }, ref) => (
  <AccordionPrimitive.Header className="flex">
    <AccordionPrimitive.Trigger
      ref={ref}
      className={cn(
        "flex flex-1 items-center justify-between py-4 text-sm font-medium cursor-pointer transition-all hover:underline text-left [&[data-state=open]>svg]:rotate-180",
        className,
      )}
      {...props}
    >
      {children}
      <ChevronDown className="h-4 w-4 shrink-0 text-muted-foreground transition-transform duration-200" />
    </AccordionPrimitive.Trigger>
  </AccordionPrimitive.Header>
));
AccordionTrigger.displayName = AccordionPrimitive.Trigger.displayName;

const AccordionContent = React.forwardRef<
  React.ElementRef<typeof AccordionPrimitive.Content>,
  React.ComponentPropsWithoutRef<typeof AccordionPrimitive.Content>
>(({ className, children, ...props }, ref) => (
  <AccordionPrimitive.Content
    ref={ref}
    className="overflow-hidden text-sm data-[state=closed]:animate-accordion-up data-[state=open]:animate-accordion-down"
    {...props}
  >
    <div className={cn("pb-4 pt-0", className)}>{children}</div>
  </AccordionPrimitive.Content>
));
AccordionContent.displayName = AccordionPrimitive.Content.displayName;

export { Accordion, AccordionItem, AccordionTrigger, AccordionContent };
create table public.profiles (
  id uuid primary key references auth.users(id) on delete cascade,
  display_name text,
  avatar_url text,
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);
grant select, insert, update on public.profiles to authenticated;
grant all on public.profiles to service_role;
alter table public.profiles enable row level security;
create policy "own profile select" on public.profiles for select to authenticated using (auth.uid() = id);
create policy "own profile insert" on public.profiles for insert to authenticated with check (auth.uid() = id);
create policy "own profile update" on public.profiles for update to authenticated using (auth.uid() = id);

create or replace function public.handle_new_user() returns trigger
language plpgsql security definer set search_path = public as $$
begin
  insert into public.profiles (id, display_name, avatar_url)
  values (new.id, coalesce(new.raw_user_meta_data->>'display_name', new.raw_user_meta_data->>'full_name', split_part(new.email,'@',1)), new.raw_user_meta_data->>'avatar_url')
  on conflict (id) do nothing;
  return new;
end $$;
create trigger on_auth_user_created after insert on auth.users for each row execute function public.handle_new_user();

create table public.projects (
  id uuid primary key default gen_random_uuid(),
  owner_id uuid not null default auth.uid(),
  name text not null check (char_length(name) between 1 and 80),
  url text not null check (char_length(url) <= 500),
  editor_url text,
  category text not null default 'Outro',
  status text not null default 'online' check (status in ('online','manutencao','rascunho')),
  tags text[] not null default '{}',
  notes text not null default '',
  source text check (source in ('lovable')),
  favorite boolean not null default false,
  last_opened_at timestamptz,
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);
create index projects_owner_idx on public.projects(owner_id);
grant select, insert, update, delete on public.projects to authenticated;
grant all on public.projects to service_role;
alter table public.projects enable row level security;

create table public.project_access (
  id uuid primary key default gen_random_uuid(),
  project_id uuid not null references public.projects(id) on delete cascade,
  user_id uuid,
  user_email text,
  nivel_acesso text not null default 'visualizador' check (nivel_acesso in ('visualizador','operador','admin')),
  status text not null default 'ativo' check (status in ('ativo','revogado')),
  granted_by uuid not null default auth.uid(),
  created_at timestamptz not null default now(),
  check (user_id is not null or user_email is not null)
);
create index project_access_project_idx on public.project_access(project_id);
create index project_access_user_idx on public.project_access(user_id);
grant select, insert, update, delete on public.project_access to authenticated;
grant all on public.project_access to service_role;
alter table public.project_access enable row level security;

create or replace function public.is_project_owner(_project_id uuid) returns boolean
language sql stable security definer set search_path = public as $$
  select exists (select 1 from public.projects where id = _project_id and owner_id = auth.uid())
$$;
create or replace function public.has_project_access(_project_id uuid, _levels text[]) returns boolean
language sql stable security definer set search_path = public as $$
  select exists (
    select 1 from public.project_access a
    where a.project_id = _project_id and a.status = 'ativo' and a.nivel_acesso = any(_levels)
      and (a.user_id = auth.uid() or lower(a.user_email) = lower(auth.jwt()->>'email'))
  )
$$;

create policy "projects select" on public.projects for select to authenticated
  using (owner_id = auth.uid() or public.has_project_access(id, array['visualizador','operador','admin']));
create policy "projects insert" on public.projects for insert to authenticated with check (owner_id = auth.uid());
create policy "projects update" on public.projects for update to authenticated
  using (owner_id = auth.uid() or public.has_project_access(id, array['operador','admin']));
create policy "projects delete" on public.projects for delete to authenticated using (owner_id = auth.uid());

create policy "access select" on public.project_access for select to authenticated
  using (public.is_project_owner(project_id) or public.has_project_access(project_id, array['admin'])
         or user_id = auth.uid() or lower(user_email) = lower(auth.jwt()->>'email'));
create policy "access insert" on public.project_access for insert to authenticated
  with check (public.is_project_owner(project_id) or public.has_project_access(project_id, array['admin']));
create policy "access update" on public.project_access for update to authenticated
  using (public.is_project_owner(project_id) or public.has_project_access(project_id, array['admin']));
create policy "access delete" on public.project_access for delete to authenticated
  using (public.is_project_owner(project_id) or public.has_project_access(project_id, array['admin']));

create or replace function public.touch_updated_at() returns trigger language plpgsql set search_path = public as $$
begin new.updated_at = now(); return new; end $$;
create trigger projects_touch before update on public.projects for each row execute function public.touch_updated_at();
create trigger profiles_touch before update on public.profiles for each row execute function public.touch_updated_at();import { QueryClient } from "@tanstack/react-query";
import { createRouter, rootRouteId } from "@tanstack/react-router";
import { describe, expect, it } from "vitest";

import { routeTree } from "@/routeTree.gen";

// Match routes without running loaders or rendering: loaders may need a server or
// network the test run lacks, and jsdom never loads the stylesheets React waits on.
describe("App routing", () => {
  it("matches a page for / instead of falling back to not found", () => {
    const router = createRouter({ routeTree, context: { queryClient: new QueryClient() } });

    const matches = router.matchRoutes("/");

    expect(matches.at(-1)?.routeId).not.toBe(rootRouteId);
  });
});
